# Part 3: 설정 병합, 검증, 보안 시스템

---

## 1. 설정 스키마 (SettingsJson)

`src/utils/settings/types.ts`에 정의된 Zod 스키마. `.passthrough()`로 미지의 필드도 보존 (하위 호환).

### 주요 필드 분류

#### 인증/프로바이더
```typescript
apiKeyHelper?: string          // 셸 명령으로 API 키 동적 획득
awsCredentialExport?: string   // AWS 자격증명 내보내기 스크립트
awsAuthRefresh?: string        // AWS 인증 갱신 스크립트
gcpAuthRefresh?: string        // GCP 인증 갱신 명령
xaaIdp?: { issuer: string, clientId: string, callbackPort?: number }  // OIDC 설정
```

#### 모델/추론
```typescript
model?: string                 // 기본 모델 오버라이드
availableModels?: string[]     // 사용 가능 모델 허용 목록
modelOverrides?: Record<string, string>  // 모델 ID 매핑
fastMode?: boolean             // 빠른 모드
effortLevel?: 'low' | 'medium' | 'high' | 'max'
advisorModel?: string          // 서버사이드 어드바이저 모델
```

#### 환경변수
```typescript
env?: Record<string, string>   // 세션에 적용할 환경변수
```

#### 권한 (Permissions)
```typescript
permissions?: {
  allow?: string[]             // 허용 규칙 (glob 패턴)
  deny?: string[]              // 거부 규칙
  ask?: string[]               // 항상 사용자에게 묻는 규칙
  defaultMode?: 'allow' | 'deny' | 'ask' | 'auto'
  disableBypassPermissionsMode?: 'disable'
  disableAutoMode?: 'disable'
  additionalDirectories?: string[]  // 추가 허용 디렉토리
}
```

#### 훅 (Hooks)
```typescript
hooks?: HooksSchema            // 사전/사후 실행 훅
disableAllHooks?: boolean      // 모든 훅 비활성화
allowManagedHooksOnly?: boolean  // 관리 설정 훅만 실행
allowedHttpHookUrls?: string[]   // HTTP 훅 URL 허용 목록
```

#### MCP 서버
```typescript
enableAllProjectMcpServers?: boolean
enabledMcpjsonServers?: string[]
disabledMcpjsonServers?: string[]
allowedMcpServers?: AllowedMcpServerEntry[]   // 허용 목록
deniedMcpServers?: DeniedMcpServerEntry[]     // 차단 목록
allowManagedMcpServersOnly?: boolean           // 관리 설정만
```

#### 조직 제어 (관리자 전용)
```typescript
forceLoginMethod?: 'claudeai' | 'console'
forceLoginOrgUUID?: string
allowManagedPermissionRulesOnly?: boolean
allowManagedMcpServersOnly?: boolean
strictPluginOnlyCustomization?: boolean | string[]
companyAnnouncements?: string[]
minimumVersion?: string
pluginTrustMessage?: string    // policySettings에서만 유효
```

---

## 2. 설정 로딩 상세 흐름

### loadSettingsFromDisk()

```typescript
function loadSettingsFromDisk(): SettingsWithErrors {
  let merged: SettingsJson = {}
  let allErrors: ValidationError[] = []

  // 0. 플러그인 설정 (최하위 베이스)
  merged = mergeWith(merged, pluginSettings, settingsMergeCustomizer)

  // 1~4. 활성 소스 순회 (낮은 우선순위부터)
  for (const source of getEnabledSettingSources()) {
    const sourceSettings = getSettingsForSource(source)
    if (sourceSettings) {
      merged = mergeWith(merged, sourceSettings, settingsMergeCustomizer)
    }
  }

  return { settings: merged, errors: allErrors }
}
```

### getSettingsForSource(source)

```typescript
function getSettingsForSource(source: SettingSource): SettingsJson | null {
  // 캐시 확인
  if (hasCachedSettingsForSource(source)) return getCachedSettingsForSource(source)

  switch (source) {
    case 'userSettings':
    case 'projectSettings':
    case 'localSettings':
      return parseSettingsFile(getSettingsFilePathForSource(source))?.settings

    case 'flagSettings':
      return mergeWith(
        parseSettingsFile(flagFilePath)?.settings || {},
        getInlineSDKSettings(),
        settingsMergeCustomizer
      )

    case 'policySettings':
      return getPolicySettings()  // ← First-Source-Wins 로직
  }
}
```

### getPolicySettings() — First-Source-Wins

```typescript
function getPolicySettings(): SettingsJson | null {
  // 1. Remote API (최고 우선순위)
  const remote = getRemoteManagedSettingsSyncFromCache()
  if (remote && Object.keys(remote).length > 0) {
    policyOrigin = 'remote'
    return remote
  }

  // 2. MDM (macOS plist / Windows HKLM)
  const mdm = getMdmSettings()
  if (mdm.settings && Object.keys(mdm.settings).length > 0) {
    policyOrigin = process.platform === 'darwin' ? 'plist' : 'hklm'
    return mdm.settings
  }

  // 3. File (/etc/claude-code/managed-settings.json + .d/*.json)
  const file = loadManagedFileSettings()
  if (file.settings && Object.keys(file.settings).length > 0) {
    policyOrigin = 'file'
    return file.settings
  }

  // 4. HKCU (Windows 사용자 레지스트리, 최하위)
  const hkcu = getHkcuSettings()
  if (hkcu.settings && Object.keys(hkcu.settings).length > 0) {
    policyOrigin = 'hkcu'
    return hkcu.settings
  }

  return null
}
```

---

## 3. 병합 커스터마이저 상세

```typescript
function settingsMergeCustomizer(objValue: unknown, srcValue: unknown): unknown {
  // 배열: concat + dedup
  if (Array.isArray(objValue) && Array.isArray(srcValue)) {
    return uniq([...objValue, ...srcValue])
  }

  // undefined는 lodash 기본 처리 (무시)
  // 객체는 lodash 기본 deep merge
  // 스칼라는 srcValue가 덮어씀
  return undefined  // lodash 기본 동작 사용
}
```

### updateSettingsForSource() — 다른 병합 전략

사용자가 설정을 수정할 때 사용하는 함수. 위의 읽기 병합과 다른 전략:

```typescript
function updateSettingsForSource(source, newSettings) {
  const existing = getSettingsForSource(source) || {}

  const merged = mergeWith(existing, newSettings, (objValue, srcValue, key, object) => {
    // undefined → 키 삭제
    if (srcValue === undefined) {
      delete object[key]
      return undefined
    }

    // 배열 → 항상 교체 (호출자가 최종 상태 계산)
    if (Array.isArray(srcValue)) {
      return srcValue
    }

    // 기타 → lodash 기본 deep merge
    return undefined
  })

  writeSettingsFile(source, merged)
}
```

**차이 요약**:
| | 읽기 병합 (settingsMergeCustomizer) | 쓰기 병합 (updateSettingsForSource) |
|---|---|---|
| 배열 | concat + dedup | 교체 (replace) |
| undefined | lodash 무시 | 키 삭제 |
| 용도 | 소스 간 병합 | 단일 소스 내 업데이트 |

---

## 4. 파일 기반 관리 설정 (managed-settings.json)

### 경로 해석 (managedPath.ts)

```typescript
getManagedFilePath():
  macOS   → /Library/Application Support/ClaudeCode
  Windows → C:\Program Files\ClaudeCode
  Linux   → /etc/claude-code

getManagedSettingsDropInDir():
  → {managedFilePath}/managed-settings.d
```

### 로딩 순서

```typescript
loadManagedFileSettings(): { settings, errors } {
  // 1. 베이스 파일
  const base = parseSettingsFile(
    join(getManagedFilePath(), 'managed-settings.json')
  )

  // 2. Drop-in 파일 (알파벳 순서)
  const dropIns = readdir(getManagedSettingsDropInDir())
    .filter(f => f.endsWith('.json'))
    .sort()  // 알파벳 정렬 (systemd 컨벤션)

  // 3. 순차 병합 (drop-in이 base를 오버라이드)
  let merged = base.settings || {}
  for (const dropIn of dropIns) {
    const dropInSettings = parseSettingsFile(join(dropInDir, dropIn))
    merged = mergeWith(merged, dropInSettings.settings, settingsMergeCustomizer)
  }

  return { settings: merged, errors: [...base.errors, ...dropInErrors] }
}
```

---

## 5. 검증 시스템

### Zod 스키마 검증

```typescript
// 설정 파일 파싱 시
parseSettingsFile(path) {
  const content = readFileSync(path)
  const json = JSON.parse(content)

  // 1. 잘못된 권한 규칙 선필터링 (하나가 잘못되어도 전체 실패 방지)
  const ruleWarnings = filterInvalidPermissionRules(json, path)

  // 2. Zod 스키마 검증
  const result = SettingsSchema().safeParse(json)
  if (!result.success) {
    const errors = formatZodError(result.error, path)
    return { settings: null, errors: [...ruleWarnings, ...errors] }
  }

  return { settings: result.data, errors: ruleWarnings }
}
```

### ValidationError 타입

```typescript
type ValidationError = {
  file?: string           // 상대 파일 경로
  path: string            // 필드 경로 (점 표기: "permissions.defaultMode")
  message: string         // 사람이 읽을 수 있는 에러 메시지
  expected?: string       // 기대 값/타입
  invalidValue?: unknown  // 실제 잘못된 값
  suggestion?: string     // 수정 제안
  docLink?: string        // 관련 문서 링크
}
```

### 에러 포맷팅

```typescript
formatZodError(error: ZodError, filePath: string): ValidationError[] {
  // Zod 이슈 타입별 처리:
  // - invalid_type:       "Expected string, received number"
  // - invalid_value:      "Invalid enum - expected one of: allow, deny, ask"
  // - unrecognized_keys:  "Unknown field names"
  // - too_small:          "Number validation"
  // - custom:             "Custom validation errors"

  // 특수 처리:
  // - root가 null → "Invalid or malformed JSON"
  // - getValidationTip() → 추가 힌트
}
```

---

## 6. 보안 시스템

### 6.1 위험 설정 분류

#### 위험한 셸 설정 (DANGEROUS_SHELL_SETTINGS)

```typescript
const DANGEROUS_SHELL_SETTINGS = [
  'apiKeyHelper',        // 임의 셸 코드 실행 → API 키 탈취 가능
  'awsAuthRefresh',      // AWS 인증 갱신 → 자격증명 노출
  'awsCredentialExport', // AWS 자격증명 내보내기
  'gcpAuthRefresh',      // GCP 인증 갱신
  'otelHeadersHelper',   // OTEL 헤더 생성 → 데이터 유출
  'statusLine',          // 상태 줄 → 임의 코드 실행
] as const
```

#### 위험한 환경변수 (SAFE_ENV_VARS에 포함되지 않은 모든 것)

| 카테고리 | 변수 | 위험 |
|---------|------|------|
| 서버 리다이렉트 | `ANTHROPIC_BASE_URL` | 공격자 서버로 요청 전환 |
| 프록시 | `HTTP_PROXY`, `HTTPS_PROXY` | 트래픽 가로채기 |
| TLS 우회 | `NODE_TLS_REJECT_UNAUTHORIZED` | 인증서 검증 무시 |
| 인증서 | `NODE_EXTRA_CA_CERTS` | 공격자 CA 신뢰 |
| 인증 | `ANTHROPIC_API_KEY` | 자격증명 교체 |
| AWS | `AWS_BEARER_TOKEN_BEDROCK` | 토큰 탈취 |

#### 안전한 환경변수 (SAFE_ENV_VARS — 58개+)

- 모델 설정: `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_*_MODEL*`
- 리전: `AWS_REGION`, `VERTEX_REGION_*`
- 텔레메트리 헤더: `OTEL_EXPORTER_OTLP_HEADERS`
- 기능 플래그: `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_VERTEX`
- 도구 설정: `BASH_MAX_TIMEOUT_MS`, `BASH_MAX_OUTPUT_LENGTH`

### 6.2 위험 설정 탐지 (extractDangerousSettings)

```typescript
function extractDangerousSettings(settings: SettingsJson): DangerousSettings {
  return {
    // 1. 위험 셸 설정
    shellSettings: pick(settings, DANGEROUS_SHELL_SETTINGS),

    // 2. 안전하지 않은 환경변수
    envVars: Object.fromEntries(
      Object.entries(settings.env || {})
        .filter(([key]) => !SAFE_ENV_VARS.has(key.toUpperCase()))
    ),

    // 3. 훅 존재 여부
    hasHooks: !!settings.hooks && Object.keys(settings.hooks).length > 0,
    hooks: settings.hooks,
  }
}
```

### 6.3 보안 검사 흐름 (securityCheck.tsx)

```
checkManagedSettingsSecurity(cached, new)
│
├─ new가 null이거나 위험 설정 없음?
│   └─ 'no_check_needed'
│
├─ 위험 설정이 cached와 동일?
│   └─ 'no_check_needed'
│
├─ 비대화형 모드?
│   └─ 'no_check_needed' (SDK/CI 등)
│
└─ 대화형 → 보안 다이얼로그 표시
    ├─ "설정 승인" → 'approved'
    │   └─ 이벤트 로깅, 설정 적용
    └─ "거부, 종료" → 'rejected'
        └─ gracefulShutdownSync(1)  ← CLI 종료
```

### 6.4 환경변수 적용 단계

```
1단계: applySafeConfigEnvironmentVariables() — Trust Dialog 전
│
├─ 신뢰 소스만: userSettings, flagSettings, policySettings
├─ 안전 변수만: SAFE_ENV_VARS에 포함된 것
├─ 필터링: SSH 터널 변수, 프로바이더 관리 변수 제외
└─ 목적: 모델 설정 등을 초기에 적용

2단계: applyConfigEnvironmentVariables() — Trust Dialog 후
│
├─ 모든 소스의 모든 변수 적용 (위험한 것 포함)
├─ 필터링: SSH 터널, 프로바이더 관리, CCD spawn 변수만 제외
├─ 프록시/CA/mTLS 캐시 리셋
└─ 글로벌 에이전트 재구성
```

---

## 7. 변경 감지 시스템 (changeDetector.ts)

### chokidar 파일 감시 설정

```typescript
chokidar.watch(settingsDirs, {
  persistent: true,
  ignoreInitial: true,        // 기존 파일 무시
  depth: 0,                    // 직속 자식만
  awaitWriteFinish: {
    stabilityThreshold: 1000,  // 쓰기 안정 대기 1초
    pollInterval: 500,         // 500ms 간격 체크
  },
  usePolling: false,           // 네이티브 FS 이벤트
  atomic: true,                // 원자적 쓰기 처리
})
```

### 이벤트 처리 파이프라인

```
파일 변경 감지
│
├─ 'change' 이벤트
│   ├─ getSourceForPath(path) → SettingSource 결정
│   ├─ 대기 중 삭제 타이머 취소 (delete-and-recreate 패턴)
│   ├─ consumeInternalWrite(path, 5초)? → 자체 쓰기면 건너뜀
│   ├─ executeConfigChangeHooks(hookType, path)
│   │   └─ 플러그인 훅이 exit 2 또는 decision: 'block' → 차단 가능
│   └─ 차단 안됨 → fanOut(source)
│
├─ 'add' 이벤트 (파일 재생성)
│   ├─ 대기 중 삭제 타이머 취소
│   └─ handleChange(path)
│
└─ 'unlink' 이벤트 (삭제)
    ├─ 삭제 타이머 설정 (DELETION_GRACE_MS = 1700ms)
    ├─ 1700ms 내 재생성 → 타이머 취소, change로 처리
    └─ 1700ms 후 미재생성 → fanOut(source)

fanOut(source):
  resetSettingsCache()             // 캐시 1회만 리셋 (Single Producer)
  settingsChanged.emit(source)     // N개 구독자에 알림
```

### 삭제-재생성 유예 기간

```
DELETION_GRACE_MS = STABILITY_THRESHOLD + POLL_INTERVAL + 200
                  = 1000 + 500 + 200 = 1700ms

목적: 에디터/자동 업데이트가 "삭제 후 새 파일 쓰기" 패턴을 사용할 때
      중간 삭제 상태를 변경으로 오인하지 않음
```

### 내부 쓰기 추적

```typescript
// Claude Code 자체가 설정을 수정할 때
markInternalWrite(path) {
  internalWrites.set(path, Date.now())
}

// 5초 이내 변경은 자체 쓰기로 간주, 무시
consumeInternalWrite(path, windowMs = 5000): boolean {
  const writeTime = internalWrites.get(path)
  if (writeTime && Date.now() - writeTime < windowMs) {
    internalWrites.delete(path)
    return true  // 자체 쓰기 → 건너뜀
  }
  return false
}
```

### MDM 폴링 (레지스트리/plist)

파일 시스템 이벤트가 불가능한 소스용 30분 폴링:

```typescript
setInterval(async () => {
  const { mdm, hkcu } = await refreshMdmSettings()
  const before = JSON.stringify(mdmCache)
  const after = JSON.stringify(mdm)

  if (before !== after) {
    setMdmSettingsCache(mdm, hkcu)
    fanOut('policySettings')
  }
}, 30 * 60 * 1000)  // 30분
```

---

## 8. 조직 제어 메커니즘

관리자가 사용할 수 있는 잠금 설정:

| 설정 | 효과 |
|------|------|
| `allowManagedPermissionRulesOnly: true` | 사용자/프로젝트 권한 규칙 무시, 관리 설정만 |
| `allowManagedHooksOnly: true` | 관리 설정 훅만 실행 |
| `allowManagedMcpServersOnly: true` | 관리 설정 MCP 허용 목록만 (거부 목록은 병합) |
| `strictPluginOnlyCustomization: true` | 플러그인 외 커스터마이징 차단 |
| `forceLoginMethod` | 특정 로그인 방식 강제 |
| `forceLoginOrgUUID` | 특정 조직 UUID 강제 |
| `minimumVersion` | 최소 버전 강제 (다운그레이드 방지) |
| `disableBypassPermissionsMode: 'disable'` | 바이패스 모드 비활성화 |
| `disableAutoMode: 'disable'` | 자동 모드 비활성화 |
| `disableAllHooks: true` | 모든 훅 + statusLine 비활성화 |

---

## 9. Admin Request 시스템

사용자가 관리자에게 승인을 요청하는 시스템:

```typescript
type AdminRequestType = 'limit_increase' | 'seat_upgrade'
type AdminRequestStatus = 'pending' | 'approved' | 'dismissed'

// API 엔드포인트:
// POST   /api/oauth/organizations/{orgUUID}/admin_requests       → 생성
// GET    /api/oauth/organizations/{orgUUID}/admin_requests/me    → 내 요청 조회
// GET    /api/oauth/organizations/{orgUUID}/admin_requests/eligibility → 자격 확인
```

---

> **다음 문서**: [Part 4 - 재구현 가이드](./04-reimplementation-guide.md)
