# Part 2: Remote Managed Settings 서비스 상세 분석

---

## 1. 모듈 구조 및 의존성

```
src/services/remoteManagedSettings/
├── index.ts            # 오케스트레이션 (639줄)
├── types.ts            # API 응답 타입 + Zod 스키마
├── syncCache.ts        # 자격 확인 (auth 의존성 있음)
├── syncCacheState.ts   # 캐시 상태 관리 (leaf 모듈, auth 의존성 없음)
└── securityCheck.tsx   # 보안 다이얼로그 (React)
```

### 의존성 그래프 (순환 방지)

```
settings.ts ──읽기──→ syncCacheState.ts  ← leaf 모듈 (auth 미포함)
                          ↑
index.ts ──쓰기──→ syncCacheState.ts
    │
    └──자격확인──→ syncCache.ts ──→ auth 모듈들
```

**설계 의도**: `settings.ts`는 CLI 시작 시 동기적으로 호출되므로, auth 모듈을 import하면 모듈 그래프가 비대해진다. `syncCacheState.ts`를 leaf로 분리하여 이를 방지한다.

---

## 2. 타입 정의

### API 응답 스키마

```typescript
// types.ts
type RemoteManagedSettingsResponse = {
  uuid: string        // 설정 UUID (서버 할당)
  checksum: string    // 서버 계산 체크섬
  settings: SettingsJson  // 실제 설정 객체
}

// 내부적으로 2단계 검증:
// 1단계: RemoteManagedSettingsResponseSchema (permissive - 순환 의존성 방지)
//   → z.object({ uuid: z.string(), checksum: z.string(), settings: z.record() })
// 2단계: SettingsSchema().safeParse() (strict - index.ts에서 수행)
```

### Fetch 결과 타입

```typescript
type RemoteManagedSettingsFetchResult = {
  success: boolean
  settings?: SettingsJson | null  // null = 304 Not Modified
  checksum?: string
  error?: string
  skipRetry?: boolean             // true면 재시도 건너뜀 (인증 오류)
}
```

---

## 3. 체크섬 계산 (ETag 호환)

```typescript
function computeChecksumFromSettings(settings: SettingsJson): string {
  // 1. 모든 객체 키를 재귀적으로 정렬
  const sorted = sortKeysDeep(settings)

  // 2. Python json.dumps(sort_keys=True, separators=(",", ":"))와 동일한 포맷
  //    공백 없이: {"key":"value"} (콤마/콜론 뒤 공백 없음)
  const normalized = jsonStringify(sorted)

  // 3. SHA256 해시
  const hash = createHash('sha256').update(normalized).digest('hex')

  return `sha256:${hash}`
}
```

**중요**: Python 서버와 동일한 JSON 직렬화 규칙을 사용해야 체크섬이 일치한다. `separators=(",", ":")`가 핵심.

---

## 4. HTTP 통신 프로토콜

### 요청

```http
POST /api/claude_code/settings HTTP/1.1
Host: api.anthropic.com
Content-Type: application/json

# Console 사용자:
x-api-key: sk-ant-...

# OAuth 사용자:
Authorization: Bearer {accessToken}
anthropic-beta: {OAUTH_BETA_HEADER}

# ETag 캐싱:
If-None-Match: "sha256:abc123def456..."

# 메타데이터:
User-Agent: Claude Code/{version}
x-organization-uuid: {orgUUID}
```

### 응답 처리

| 상태 | 의미 | 클라이언트 동작 |
|------|------|---------------|
| 200 OK | 새 설정 있음 | 파싱 → 검증 → 보안 검사 → 캐시 저장 |
| 304 Not Modified | 캐시 유효 | `{ settings: null }` 반환, 캐시 유지 |
| 204 No Content | 미구성 | `{ settings: {} }` 반환, 캐시 파일 삭제 |
| 404 Not Found | 기능 비활성 | 204와 동일 처리 |
| 401/403 | 인증 오류 | `skipRetry: true`, fail-open |
| 5xx/timeout | 서버 오류 | 재시도 (지수 백오프) |

---

## 5. 재시도 전략

```typescript
const SETTINGS_TIMEOUT_MS = 10_000      // 개별 요청 타임아웃: 10초
const DEFAULT_MAX_RETRIES = 5           // 최대 재시도: 5회 (총 6회 시도)
const LOADING_PROMISE_TIMEOUT_MS = 30_000  // 전체 로딩 타임아웃: 30초

// 지수 백오프 (getRetryDelay 함수)
// attempt 0: ~1초
// attempt 1: ~2초
// attempt 2: ~4초
// attempt 3: ~8초
// attempt 4: ~16초

fetchWithRetry(cachedChecksum) {
  for (attempt = 0; attempt <= DEFAULT_MAX_RETRIES; attempt++) {
    const result = await fetchRemoteManagedSettings(cachedChecksum)

    if (result.success) return result
    if (result.skipRetry) return result  // 인증 오류는 재시도 무의미

    if (attempt < DEFAULT_MAX_RETRIES) {
      await sleep(getRetryDelay(attempt))
    }
  }
  return lastResult  // 모든 재시도 실패
}
```

---

## 6. 인증 헤더 획득

```typescript
getRemoteSettingsAuthHeaders():
  // 우선순위 1: API 키 (Console 사용자)
  try {
    const key = getAnthropicApiKeyWithSource(
      skipRetrievingKeyFromApiKeyHelper: true  // ← 순환 의존성 방지
    )
    return { headers: { 'x-api-key': key } }
  }

  // 우선순위 2: OAuth 토큰 (Claude.ai 사용자)
  try {
    const tokens = getClaudeAIOAuthTokens()
    return {
      headers: {
        'Authorization': `Bearer ${tokens.accessToken}`,
        'anthropic-beta': OAUTH_BETA_HEADER
      }
    }
  }

  // 둘 다 없으면 에러
  return { error: 'No authentication available' }
```

**`skipRetrievingKeyFromApiKeyHelper: true`의 의미**: `apiKeyHelper`는 settings에서 읽어오는데, settings 로딩 중에 settings를 참조하면 순환 의존성이 발생한다. 따라서 API 키 헬퍼를 건너뛰고 직접 환경변수/설정에서만 키를 읽는다.

---

## 7. 캐시 상태 관리 (syncCacheState.ts)

### 상태 변수

```typescript
let sessionCache: SettingsJson | null = null   // 메모리 캐시
let eligible: boolean | undefined              // 자격 tri-state
const SETTINGS_FILENAME = 'remote-settings.json'
```

### 핵심 함수

```typescript
// 메모리 캐시 설정
setSessionCache(value: SettingsJson | null): void

// 모든 상태 리셋
resetSyncCache(): void

// 자격 상태 설정
setEligibility(v: boolean): boolean

// 캐시 파일 경로
getSettingsPath(): string  // ~/.claude/remote-settings.json

// 동기적 캐시 읽기 (settings.ts에서 호출)
getRemoteManagedSettingsSyncFromCache(): SettingsJson | null {
  if (eligible !== true) return null    // 자격 미판정 시 null
  if (sessionCache) return sessionCache  // 메모리 히트
  // 파일에서 동기 로드
  const fileContent = readFileSync(getSettingsPath())
  sessionCache = JSON.parse(fileContent)
  return sessionCache
}
```

---

## 8. 자격 확인 (syncCache.ts)

```typescript
isRemoteManagedSettingsEligible(): boolean {
  // 결과 캐싱 (한 번만 계산)
  if (cached !== undefined) return cached

  // 기본 필터
  if (getAPIProvider() !== 'firstParty') return false
  if (!isFirstPartyAnthropicBaseUrl()) return false
  if (process.env.CLAUDE_CODE_ENTRYPOINT === 'local-agent') return false

  // OAuth 사용자
  const tokens = getClaudeAIOAuthTokens()
  if (tokens) {
    if (tokens.subscriptionType === null) return true  // 외부 주입, API가 판단
    if (['enterprise', 'team'].includes(tokens.subscriptionType)
        && tokens.scope?.includes(CLAUDE_AI_INFERENCE_SCOPE)) return true
  }

  // Console 사용자 (API 키)
  if (getActualApiKey()) return true

  return false
}
```

---

## 9. 전체 로딩 라이프사이클

```
┌─────────────────────────────────────────────────────────────────┐
│                    loadRemoteManagedSettings()                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  1. 자격 확인                                                     │
│     isRemoteManagedSettingsEligible() → false면 즉시 종료         │
│                                                                  │
│  2. 로딩 Promise 설정                                             │
│     initializeRemoteManagedSettingsLoadingPromise()              │
│     └─ 30초 타임아웃 + resolve 콜백 캡처                           │
│                                                                  │
│  3. 빠른 경로: 캐시 파일 로드                                      │
│     const cached = loadFromFile()                               │
│     if (cached) {                                                │
│       setSessionCache(cached)                                   │
│       resolve()  ← 대기 중인 시스템 즉시 해제                      │
│     }                                                            │
│                                                                  │
│  4. 비동기: 최신 설정 fetch                                       │
│     fetchAndLoadRemoteManagedSettings()                         │
│     ├─ fetchWithRetry(cachedChecksum)                           │
│     │   └─ 200/304/204/404/error 처리                            │
│     ├─ 보안 검사 (위험 설정 변경 시)                                │
│     ├─ setSessionCache(newSettings)                             │
│     └─ saveSettings(newSettings)  → 파일에 저장                   │
│                                                                  │
│  5. 백그라운드 폴링 시작                                           │
│     startBackgroundPolling()                                    │
│     └─ setInterval(pollRemoteSettings, 60 * 60 * 1000)         │
│         └─ .unref()  ← 프로세스 종료를 막지 않음                   │
│                                                                  │
│  6. 변경 감지 시                                                   │
│     settingsChangeDetector.notifyChange('policySettings')       │
│     └─ resetSettingsCache() → emit → 구독자 알림                  │
│                                                                  │
│  finally:                                                        │
│     resolve()  ← 어떤 경우든 Promise 해제 (fail-open)             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. 백그라운드 폴링

```typescript
const POLLING_INTERVAL_MS = 60 * 60 * 1000  // 1시간

startBackgroundPolling() {
  pollingInterval = setInterval(async () => {
    const before = JSON.stringify(getSessionCache())
    await fetchAndLoadRemoteManagedSettings()
    const after = JSON.stringify(getSessionCache())

    if (before !== after) {
      settingsChangeDetector.notifyChange('policySettings')
    }
  }, POLLING_INTERVAL_MS)

  pollingInterval.unref()  // 프로세스 종료 방해 안함
}

stopBackgroundPolling() {
  clearInterval(pollingInterval)
}
```

---

## 11. 인증 상태 변경 시 갱신

```typescript
// 로그인/로그아웃 시 호출
async refreshRemoteManagedSettings() {
  // 1. 모든 캐시 클리어
  await clearRemoteManagedSettingsCache()
  //    ├─ sessionCache = null
  //    ├─ 파일 캐시 삭제
  //    ├─ 자격 캐시 리셋
  //    └─ 폴링 중지

  // 2. 자격 재확인 후 재fetch
  if (isRemoteManagedSettingsEligible()) {
    await fetchAndLoadRemoteManagedSettings()
    startBackgroundPolling()
  }

  // 3. 변경 알림
  settingsChangeDetector.notifyChange('policySettings')
}
```

---

## 12. Policy Limits 서비스 (동일 패턴)

Policy Limits는 Remote Settings와 거의 동일한 패턴을 따르되, 몇 가지 차이가 있다:

### 공통점
- 동일한 3계층 캐시 (메모리 → 파일 → HTTP ETag)
- 동일한 자격 확인 로직 (Team/Enterprise만)
- 동일한 재시도 전략 (5회, 지수 백오프)
- 동일한 60분 폴링
- 동일한 fail-open

### 차이점

| 항목 | Remote Settings | Policy Limits |
|------|----------------|---------------|
| HTTP 메서드 | POST | GET |
| 반환 형태 | `SettingsJson` (전체 설정 객체) | `Record<string, { allowed: boolean }>` |
| 적용 방식 | 설정 병합 (policySettings) | `isPolicyAllowed(policy)` 동기 체크 |
| 보안 검사 | 위험 설정 다이얼로그 | 없음 |
| Fail-closed 예외 | 없음 | `allow_product_feedback` (essential-traffic) |
| OAuth 추가 조건 | 없음 | `CLAUDE_AI_INFERENCE_SCOPE` 필요 |

### isPolicyAllowed() 동기 체크

```typescript
isPolicyAllowed(policy: string): boolean {
  const restrictions = getRestrictionsFromCache()  // 동기, I/O 없음 (캐시 히트)

  // 캐시 없음 + essential-traffic-only + 특정 정책 → fail-closed
  if (!restrictions && isEssentialTrafficOnly()
      && ESSENTIAL_TRAFFIC_DENY_ON_MISS.includes(policy)) {
    return false
  }

  // 캐시 없음 → fail-open (허용)
  if (!restrictions) return true

  // 정책 존재 → allowed 플래그 반환
  return restrictions[policy]?.allowed ?? true  // 미정의 = 허용
}
```

---

## 13. 재구현 시 핵심 포인트

### 반드시 가져가야 할 패턴

1. **3계층 캐시**: 메모리 → 파일 → HTTP ETag. 시작 속도와 오프라인 내성 모두 확보
2. **Fail-Open**: 서버 장애가 클라이언트를 죽이지 않음
3. **ETag 체크섬**: 대역폭 절약 + 변경 감지
4. **Loading Promise + 타임아웃**: 비동기 로딩이 시작을 영구 차단하지 않음
5. **자격 사전 확인**: 불필요한 API 호출 방지

### 단순화 가능한 부분

1. **MDM/레지스트리 지원**: 독립 서비스에서는 불필요 (Remote API + File로 충분)
2. **First-Source-Wins**: 정책 소스가 하나면 불필요
3. **보안 다이얼로그**: 서비스 특성에 따라 필요 여부 결정
4. **순환 의존성 분리**: 모듈 구조에 따라 다름

---

> **다음 문서**: [Part 3 - 설정 병합, 검증, 보안 시스템](./03-settings-merge-validation-security.md)
