# Part 1: Managed Service 아키텍처 전체 구조

> Claude Code의 조직 단위 설정 공유 시스템을 분석하고,
> 이를 차용한 독립 서비스 재구현을 위한 아키텍처 레퍼런스 문서

---

## 1. 시스템 개요

Claude Code는 **조직(Organization) 관리자가 설정을 중앙에서 관리**하고, 개별 CLI 인스턴스가 이를 자동으로 수신/적용하는 구조를 가진다. 이 시스템은 두 가지 독립적인 서비스로 구성된다:

```
┌─────────────────────────────────────────────────────────┐
│                    Admin Console                         │
│         (조직 관리자가 설정/정책을 구성)                    │
└────────────┬──────────────────────┬─────────────────────┘
             │                      │
    ┌────────▼────────┐    ┌───────▼────────┐
    │ Remote Managed   │    │ Policy Limits  │
    │ Settings API     │    │ API            │
    │ (설정 값 전달)     │    │ (기능 제한 플래그) │
    └────────┬────────┘    └───────┬────────┘
             │                      │
    ┌────────▼──────────────────────▼─────────────────────┐
    │              CLI Instance (Client)                    │
    │  ┌─────────────┐  ┌──────────┐  ┌───────────────┐  │
    │  │ Settings     │  │ Policy   │  │ Change        │  │
    │  │ Merger       │  │ Checker  │  │ Detector      │  │
    │  └─────────────┘  └──────────┘  └───────────────┘  │
    └─────────────────────────────────────────────────────┘
```

### 1.1 Remote Managed Settings

**역할**: 조직 레벨의 설정 값(환경변수, 모델, 권한 규칙, 훅, MCP 서버 등)을 API로 전달

- 소스 코드: `src/services/remoteManagedSettings/`
- API 엔드포인트: `POST /api/claude_code/settings`
- 캐시 파일: `~/.claude/remote-settings.json`

### 1.2 Policy Limits

**역할**: 조직 레벨의 기능 허용/차단 플래그 (예: 원격 세션 허용, 피드백 허용 등)

- 소스 코드: `src/services/policyLimits/`
- API 엔드포인트: `GET /api/claude_code/policy_limits`
- 캐시 파일: `~/.claude/policy-limits.json`

---

## 2. 설정 소스 계층 구조 (Settings Hierarchy)

5단계 설정 소스가 있으며, **낮은 번호가 낮은 우선순위**이다.

```
우선순위 (낮음 → 높음)
─────────────────────────────────────────────────────────
1. userSettings      │ ~/.claude/settings.json
                     │ 사용자 개인 설정
─────────────────────────────────────────────────────────
2. projectSettings   │ .claude/settings.json
                     │ 프로젝트 공유 설정 (git 추적)
─────────────────────────────────────────────────────────
3. localSettings     │ .claude/settings.local.json
                     │ 프로젝트 로컬 설정 (gitignored)
─────────────────────────────────────────────────────────
4. flagSettings      │ CLI --settings 플래그 또는 SDK inline
                     │ 실행 시점 오버라이드
─────────────────────────────────────────────────────────
5. policySettings    │ 조직 관리 설정 (최고 우선순위)
                     │ ★ 사용자가 오버라이드 불가
─────────────────────────────────────────────────────────
```

### 2.1 policySettings 내부 우선순위 (First-Source-Wins)

policySettings는 내부적으로 4개 소스 중 **가장 높은 우선순위의 비어있지 않은 첫 번째 소스**만 사용한다 (병합하지 않음):

```
1. Remote API         ← 가장 높음 (서버에서 전달)
2. MDM (HKLM/plist)   ← OS 레벨 관리자 전용 (macOS/Windows)
3. File               ← /etc/claude-code/managed-settings.json + .d/*.json
4. HKCU               ← Windows 사용자 레지스트리 (가장 낮음)
```

### 2.2 병합 전략

```typescript
// lodash mergeWith 사용
settingsMergeCustomizer(objValue, srcValue):
  - 배열: concat + dedup (uniq)
  - 객체: deep merge (재귀)
  - undefined: 키 삭제 (삭제 마커)
  - 기타: 높은 우선순위 값이 덮어씀
```

**핵심 원칙**:
- `policySettings`가 최종 병합 단계이므로 항상 승리
- 배열은 **누적**됨 (허용 목록 등)
- `undefined` 값은 **명시적 삭제**를 의미
- `updateSettingsForSource()`에서는 배열이 항상 **교체**됨 (호출자가 최종 상태 계산)

---

## 3. 핵심 데이터 흐름

### 3.1 CLI 시작 시 초기화 순서

```
Phase 1: Early Init (src/entrypoints/init.ts)
│
├─ enableConfigs()                          # 설정 파일 로드
├─ applySafeConfigEnvironmentVariables()    # 안전한 환경변수만 먼저 적용
│   └─ SAFE_ENV_VARS에 포함된 것만 (모델, 리전, 텔레메트리 등)
│
├─ initializeRemoteManagedSettingsLoadingPromise()  # 비동기 로딩 Promise 생성
│   └─ 30초 타임아웃 (데드락 방지)
├─ initializePolicyLimitsLoadingPromise()            # 동일 패턴
│
├─ configureGlobalAgents()                  # 프록시 설정
└─ preconnectAnthropicApi()                 # TCP+TLS 워밍업

Phase 2: Main Load (src/main.tsx) — 비동기, fire-and-forget
│
├─ void loadRemoteManagedSettings()
│   ├─ 캐시 파일이 있으면 즉시 Promise resolve (빠른 경로)
│   ├─ API에서 최신 설정 fetch (백그라운드)
│   ├─ 보안 검사 (위험 설정 변경 시 사용자 승인)
│   └─ startBackgroundPolling() — 60분 간격
│
└─ void loadPolicyLimits()
    ├─ 동일한 캐시-우선 + fetch 패턴
    └─ startBackgroundPolling() — 60분 간격

Phase 3: Post-Trust (사용자 신뢰 확인 후)
│
├─ waitForRemoteManagedSettingsToLoad()
├─ applyConfigEnvironmentVariables()        # 모든 환경변수 적용 (위험한 것 포함)
└─ doInitializeTelemetry()
```

### 3.2 설정 Fetch → 적용 흐름

```
fetchAndLoadRemoteManagedSettings()
│
├─ 1. 캐시된 설정 로드 (파일)
├─ 2. 체크섬 계산: SHA256(sortedJSON)
├─ 3. HTTP 요청
│      POST /api/claude_code/settings
│      If-None-Match: "sha256:abc123..."
│
├─ 4. 응답 처리
│      200 → 새 설정 (파싱 + Zod 검증)
│      304 → 캐시 유효 (변경 없음)
│      204/404 → 빈 설정 (미구성)
│      401/403 → 인증 오류 (재시도 안함)
│      timeout/network → 재시도 (최대 5회, 지수 백오프)
│
├─ 5. 보안 검사
│      checkManagedSettingsSecurity(cached, new)
│      ├─ 위험 설정 변경 없음 → 'no_check_needed'
│      ├─ 사용자 승인 → 'approved'
│      └─ 사용자 거부 → 'rejected' → exit(1)
│
├─ 6. 캐시 업데이트
│      setSessionCache(settings)     # 메모리
│      saveSettings(settings)        # 파일
│
└─ 7. 변경 알림
       settingsChangeDetector.notifyChange('policySettings')
       └─ resetSettingsCache() → emit → 모든 구독자에 전파
```

---

## 4. 3계층 캐시 아키텍처

```
┌───────────────────────────────────────────────────┐
│ Layer 1: Session Cache (메모리)                    │
│   - 가장 빠름 (I/O 없음)                           │
│   - setSessionCache() / getSessionCache()          │
│   - CLI 프로세스 수명과 동일                         │
├───────────────────────────────────────────────────┤
│ Layer 2: File Cache (디스크)                       │
│   - ~/.claude/remote-settings.json                │
│   - ~/.claude/policy-limits.json                  │
│   - 세션 간 지속 (CLI 재시작 시 빠른 복구)           │
│   - JSON, mode 0o600 (보안)                       │
├───────────────────────────────────────────────────┤
│ Layer 3: HTTP Cache (ETag)                        │
│   - If-None-Match: "sha256:..." 헤더              │
│   - 304 Not Modified → 네트워크 대역폭 절약          │
│   - 서버 체크섬과 클라이언트 체크섬 비교              │
└───────────────────────────────────────────────────┘

캐시 무효화:
  - resetSettingsCache()      → 병합 캐시 리셋
  - clearCache()              → 3계층 모두 클리어
  - refreshSettings()         → 클리어 후 재fetch (로그인/로그아웃 시)
```

---

## 5. Fail-Open 설계 원칙

**핵심**: 원격 시스템 장애가 CLI 사용을 차단하지 않음

| 상황 | 동작 |
|------|------|
| API fetch 실패 | 캐시된 설정 사용 |
| 캐시도 없음 | 원격 설정 없이 계속 |
| 인증 오류 (401/403) | 재시도 안함, fail-open |
| 스키마 검증 실패 | 에러 로깅, 설정 무시 |
| 타임아웃 (10초) | 재시도 후 fail-open |
| Loading Promise 30초 초과 | 타임아웃, 계속 진행 |

**예외**: `allow_product_feedback` 정책은 essential-traffic-only 모드에서 **fail-closed** (HIPAA 등 규제 준수)

---

## 6. 자격 확인 (Eligibility)

API 호출 전에 클라이언트 측에서 불필요한 요청을 사전 차단한다:

```
isRemoteManagedSettingsEligible()
│
├─ 3P 프로바이더? → NO (first-party만)
├─ 커스텀 Base URL? → NO
├─ local-agent VM? → NO
│
├─ OAuth 토큰 있음?
│   ├─ subscriptionType === null → YES (API가 판단)
│   ├─ subscriptionType ∈ [enterprise, team] → YES
│   └─ 기타 → 계속
│
├─ API 키 있음? → YES (Console 사용자)
└─ 기타 → NO
```

결과는 **캐시**되며, tri-state로 관리:
- `undefined`: 아직 판정 안됨
- `true`: 자격 있음
- `false`: 자격 없음 (API 호출 건너뜀)

---

## 7. 핵심 파일 맵

### Remote Managed Settings
| 파일 | 역할 | 핵심 함수 |
|------|------|----------|
| `src/services/remoteManagedSettings/index.ts` | 오케스트레이션 | `loadRemoteManagedSettings()`, `startBackgroundPolling()` |
| `src/services/remoteManagedSettings/types.ts` | 타입 정의 | `RemoteManagedSettingsResponse` |
| `src/services/remoteManagedSettings/syncCache.ts` | 자격 확인 | `isRemoteManagedSettingsEligible()` |
| `src/services/remoteManagedSettings/syncCacheState.ts` | 캐시 상태 (leaf) | `setSessionCache()`, `getRemoteManagedSettingsSyncFromCache()` |
| `src/services/remoteManagedSettings/securityCheck.tsx` | 보안 다이얼로그 | `checkManagedSettingsSecurity()` |

### Policy Limits
| 파일 | 역할 | 핵심 함수 |
|------|------|----------|
| `src/services/policyLimits/index.ts` | 오케스트레이션 | `loadPolicyLimits()`, `isPolicyAllowed()` |
| `src/services/policyLimits/types.ts` | 타입 정의 | `PolicyLimitsResponse` |

### Settings System
| 파일 | 역할 | 핵심 함수 |
|------|------|----------|
| `src/utils/settings/settings.ts` | 설정 로딩/병합 | `getInitialSettings()`, `settingsMergeCustomizer()` |
| `src/utils/settings/types.ts` | 스키마 정의 | `SettingsSchema`, `SettingsJson` |
| `src/utils/settings/constants.ts` | 소스 정의 | `SETTING_SOURCES`, `SettingSource` |
| `src/utils/settings/validation.ts` | 검증 | `formatZodError()`, `filterInvalidPermissionRules()` |
| `src/utils/settings/changeDetector.ts` | 변경 감지 | `settingsChangeDetector` (chokidar) |
| `src/utils/settings/managedPath.ts` | 경로 해석 | `getManagedFilePath()` |
| `src/utils/settings/mdm/settings.ts` | MDM 프로필 | `getMdmSettings()`, `startMdmSettingsLoad()` |

### Environment & Security
| 파일 | 역할 | 핵심 함수 |
|------|------|----------|
| `src/utils/managedEnv.ts` | 환경변수 필터링 | `applySafeConfigEnvironmentVariables()` |
| `src/utils/managedEnvConstants.ts` | 안전/위험 변수 목록 | `SAFE_ENV_VARS`, `DANGEROUS_SHELL_SETTINGS` |
| `src/components/ManagedSettingsSecurityDialog/utils.ts` | 위험 설정 추출 | `extractDangerousSettings()` |

---

## 8. 핵심 설계 패턴 요약

| 패턴 | 설명 | 적용 위치 |
|------|------|----------|
| **Fail-Open** | 원격 장애 시 차단하지 않고 계속 동작 | 전체 시스템 |
| **Cache-First + Async Refresh** | 캐시로 즉시 시작, 백그라운드에서 최신화 | Settings/Policy 로딩 |
| **ETag Caching** | SHA256 체크섬 기반 HTTP 304 | API 통신 |
| **First-Source-Wins** | 정책 소스 중 최고 우선순위 하나만 사용 | policySettings |
| **Tri-State Eligibility** | undefined/true/false로 사전 필터링 | 자격 확인 |
| **Circular Dependency Breaking** | leaf 모듈 분리로 import cycle 방지 | syncCacheState.ts |
| **Single Producer, N Consumers** | 캐시 리셋 1회 → N개 구독자 알림 | changeDetector |
| **Delete-and-Recreate Grace** | 1.7초 유예기간으로 오탐 방지 | 파일 감시 |
| **Dangerous Settings Gate** | 위험 설정 변경 시 사용자 승인 필수 | 보안 다이얼로그 |

---

> **다음 문서**: [Part 2 - Remote Settings 서비스 상세 분석](./02-remote-settings-service.md)
