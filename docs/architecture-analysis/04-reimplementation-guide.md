# Part 4: 재구현 가이드 — 조직 설정 공유 서비스

> Claude Code의 Managed Service 아키텍처를 참고하여,
> Claude/Codex 사용 환경을 조직 단위로 공유하고 자동 업데이트하는 독립 서비스를 바닥부터 구현하기 위한 가이드

---

## 1. 재구현 대상 범위

### Claude Code에서 가져올 핵심 개념

| 개념 | Claude Code 구현 | 재구현 시 역할 |
|------|-----------------|---------------|
| Remote Managed Settings | API → 설정 fetch/캐시/적용 | 조직 설정 배포 서버 + 클라이언트 |
| Policy Limits | 기능 허용/차단 플래그 | 기능 게이트 시스템 |
| Settings Hierarchy | 5계층 병합 | 설정 우선순위 관리 |
| ETag Caching | SHA256 체크섬 + 304 | 효율적 동기화 |
| Fail-Open | 서버 장애 시 계속 동작 | 안정성 보장 |
| Change Detection | 파일 감시 + 폴링 | 실시간 설정 반영 |
| Security Check | 위험 설정 승인 | 보안 게이트 |

### 제외 (단순화) 대상

| 개념 | 제외 이유 |
|------|----------|
| MDM/레지스트리 | OS 수준 배포 불필요 (API + File로 충분) |
| First-Source-Wins | 정책 소스가 단일이면 불필요 |
| OAuth 자격 확인 | 자체 인증 시스템 사용 |
| Admin Request | 초기 단계에서는 불필요 |

---

## 2. 전체 시스템 아키텍처

```
┌────────────────────────────────────────────────────────────────┐
│                     Admin Dashboard (Web)                       │
│  조직 관리자가 설정/정책을 구성, 배포 상태 모니터링                   │
└───────────┬────────────────────────────┬───────────────────────┘
            │ CRUD                       │ CRUD
  ┌─────────▼─────────┐       ┌─────────▼─────────┐
  │  Settings API      │       │  Policy API        │
  │  /org/{id}/settings│       │  /org/{id}/policies│
  │                    │       │                    │
  │  - CRUD 설정       │       │  - CRUD 정책       │
  │  - 버전 관리       │       │  - 기능 게이트      │
  │  - ETag 응답       │       │  - 감사 로그        │
  └─────────┬─────────┘       └─────────┬─────────┘
            │                           │
            │  fetch + ETag             │  fetch + ETag
  ┌─────────▼───────────────────────────▼─────────────────────┐
  │                    Client SDK / CLI Plugin                  │
  │                                                            │
  │  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌──────────┐ │
  │  │ Fetcher  │  │ Cache     │  │ Merger   │  │ Watcher  │ │
  │  │ (HTTP)   │  │ (3-tier)  │  │ (설정    │  │ (변경    │ │
  │  │          │  │           │  │  병합)   │  │  감지)   │ │
  │  └──────────┘  └───────────┘  └──────────┘  └──────────┘ │
  │                                                            │
  │  적용 대상: Claude CLI, Codex CLI, 커스텀 도구 등            │
  └────────────────────────────────────────────────────────────┘
```

---

## 3. 서버 사이드 설계

### 3.1 데이터 모델

```typescript
// 조직
interface Organization {
  id: string           // UUID
  name: string
  createdAt: Date
  updatedAt: Date
}

// 조직 설정 (버전 관리)
interface OrgSettings {
  id: string           // UUID
  orgId: string        // FK → Organization
  version: number      // 증가하는 버전 번호
  checksum: string     // SHA256(normalized JSON)
  settings: SettingsJson  // 실제 설정 값
  createdBy: string    // 수정한 관리자
  createdAt: Date
  isActive: boolean    // 현재 활성 버전
}

// 정책 (기능 게이트)
interface OrgPolicy {
  id: string
  orgId: string
  restrictions: Record<string, { allowed: boolean; reason?: string }>
  checksum: string
  version: number
  createdAt: Date
  isActive: boolean
}

// 감사 로그
interface AuditLog {
  id: string
  orgId: string
  action: 'settings_created' | 'settings_updated' | 'policy_updated' | 'settings_applied'
  actorId: string
  metadata: Record<string, unknown>
  createdAt: Date
}
```

### 3.2 API 설계

```
Settings API
─────────────────────────────────────────────
GET    /api/orgs/{orgId}/settings
       Headers: If-None-Match: "sha256:..."
       Response: 200 (새 설정) | 304 (변경 없음) | 404 (미구성)

PUT    /api/orgs/{orgId}/settings
       Body: { settings: SettingsJson }
       Response: 200 { id, version, checksum, settings }

GET    /api/orgs/{orgId}/settings/history
       Query: ?limit=20&offset=0
       Response: 200 [{ version, checksum, createdBy, createdAt }]

GET    /api/orgs/{orgId}/settings/versions/{version}
       Response: 200 { settings, createdBy, createdAt }

POST   /api/orgs/{orgId}/settings/rollback
       Body: { targetVersion: number }
       Response: 200 { newVersion, settings }

Policy API
─────────────────────────────────────────────
GET    /api/orgs/{orgId}/policies
       Headers: If-None-Match: "sha256:..."
       Response: 200 | 304 | 404

PUT    /api/orgs/{orgId}/policies
       Body: { restrictions: Record<string, { allowed: boolean }> }

GET    /api/orgs/{orgId}/audit-log
       Query: ?action=settings_updated&limit=50
```

### 3.3 ETag 응답 구현

```typescript
// Claude Code와 동일한 체크섬 계산
function computeChecksum(data: object): string {
  const sorted = sortKeysDeep(data)
  // Python json.dumps(sort_keys=True, separators=(",", ":")) 호환
  const normalized = JSON.stringify(sorted)  // 공백 없음
  const hash = createHash('sha256').update(normalized).digest('hex')
  return `sha256:${hash}`
}

// GET /api/orgs/{orgId}/settings 핸들러
async function getOrgSettings(req, res) {
  const { orgId } = req.params
  const clientETag = req.headers['if-none-match']

  const settings = await db.orgSettings.findActive(orgId)
  if (!settings) return res.status(404).json({ error: 'Not configured' })

  // ETag 비교
  if (clientETag === settings.checksum) {
    return res.status(304).end()
  }

  res.setHeader('ETag', settings.checksum)
  res.json({
    id: settings.id,
    version: settings.version,
    checksum: settings.checksum,
    settings: settings.settings,
  })
}
```

---

## 4. 클라이언트 사이드 설계

### 4.1 모듈 구조

```
client-sdk/
├── src/
│   ├── fetcher.ts          # HTTP 통신 + 재시도
│   ├── cache.ts            # 3계층 캐시 (메모리/파일/ETag)
│   ├── merger.ts           # 설정 병합 로직
│   ├── watcher.ts          # 파일 감시 + 폴링
│   ├── security.ts         # 위험 설정 검사
│   ├── eligibility.ts      # 자격 확인
│   ├── types.ts            # 타입 + Zod 스키마
│   ├── constants.ts        # 설정 소스, 경로, 타임아웃
│   └── index.ts            # 공개 API (초기화/설정 접근)
├── config/
│   └── managed-settings.json  # 로컬 관리 설정 파일
└── cache/
    ├── remote-settings.json   # 원격 설정 캐시
    └── policy-limits.json     # 정책 캐시
```

### 4.2 Fetcher 모듈 (Claude Code 패턴 차용)

```typescript
// fetcher.ts
interface FetchResult<T> {
  success: boolean
  data?: T | null       // null = 304 Not Modified
  checksum?: string
  error?: string
  skipRetry?: boolean
}

const CONFIG = {
  TIMEOUT_MS: 10_000,           // 요청 타임아웃
  MAX_RETRIES: 5,               // 최대 재시도
  POLLING_INTERVAL_MS: 60 * 60 * 1000,  // 1시간 폴링
  LOADING_TIMEOUT_MS: 30_000,   // 로딩 Promise 타임아웃
}

async function fetchWithRetry<T>(
  url: string,
  cachedChecksum: string | null,
  authHeaders: Record<string, string>,
): Promise<FetchResult<T>> {
  for (let attempt = 0; attempt <= CONFIG.MAX_RETRIES; attempt++) {
    const result = await fetchOnce<T>(url, cachedChecksum, authHeaders)

    if (result.success) return result
    if (result.skipRetry) return result  // 인증 오류

    if (attempt < CONFIG.MAX_RETRIES) {
      await sleep(getRetryDelay(attempt))
    }
  }
  return { success: false, error: 'Max retries exceeded' }
}

function getRetryDelay(attempt: number): number {
  // 지수 백오프: ~1s, ~2s, ~4s, ~8s, ~16s
  return Math.min(1000 * Math.pow(2, attempt), 30_000) + Math.random() * 1000
}
```

### 4.3 Cache 모듈

```typescript
// cache.ts
class SettingsCache<T> {
  private sessionCache: T | null = null
  private filePath: string
  private eligible: boolean | undefined = undefined

  constructor(filePath: string) {
    this.filePath = filePath
  }

  // Layer 1: 메모리
  getFromMemory(): T | null {
    return this.sessionCache
  }

  setMemory(value: T | null): void {
    this.sessionCache = value
  }

  // Layer 2: 파일
  getFromFile(): T | null {
    if (this.eligible !== true) return null
    if (this.sessionCache) return this.sessionCache

    try {
      const content = readFileSync(this.filePath, 'utf-8')
      this.sessionCache = JSON.parse(content)
      return this.sessionCache
    } catch {
      return null
    }
  }

  saveToFile(data: T): void {
    writeFileSync(this.filePath, JSON.stringify(data, null, 2), { mode: 0o600 })
  }

  deleteFile(): void {
    try { unlinkSync(this.filePath) } catch {}
  }

  // Layer 3: ETag는 fetcher에서 관리

  // 전체 리셋
  clear(): void {
    this.sessionCache = null
    this.deleteFile()
  }

  // 자격 관리
  setEligibility(v: boolean): void { this.eligible = v }
  isEligible(): boolean | undefined { return this.eligible }
}
```

### 4.4 Merger 모듈

```typescript
// merger.ts
import { mergeWith, uniq } from 'lodash'

type SettingSource = 'userSettings' | 'projectSettings' | 'localSettings'
                   | 'flagSettings' | 'policySettings'

// 읽기 병합: 소스 간 합치기
function settingsMergeCustomizer(objValue: unknown, srcValue: unknown): unknown {
  if (Array.isArray(objValue) && Array.isArray(srcValue)) {
    return uniq([...objValue, ...srcValue])  // 배열: concat + dedup
  }
  return undefined  // 기타: lodash 기본 deep merge
}

// 모든 소스 병합
function mergeAllSettings(sources: Map<SettingSource, SettingsJson>): SettingsJson {
  const priority: SettingSource[] = [
    'userSettings',     // 최하위
    'projectSettings',
    'localSettings',
    'flagSettings',
    'policySettings',   // 최상위
  ]

  let merged: SettingsJson = {}
  for (const source of priority) {
    const settings = sources.get(source)
    if (settings) {
      merged = mergeWith(merged, settings, settingsMergeCustomizer)
    }
  }
  return merged
}
```

### 4.5 Watcher 모듈

```typescript
// watcher.ts
import chokidar from 'chokidar'

interface WatcherConfig {
  settingsFiles: string[]       // 감시할 설정 파일 경로들
  stabilityThreshold: number    // 쓰기 안정 대기 (ms)
  deletionGraceMs: number       // 삭제 유예 (ms)
  mdmPollIntervalMs: number     // MDM 폴링 간격 (ms, 미사용 시 0)
}

class SettingsWatcher {
  private subscribers: Set<(source: string) => void> = new Set()
  private pendingDeletions: Map<string, NodeJS.Timeout> = new Map()
  private internalWrites: Map<string, number> = new Map()

  subscribe(callback: (source: string) => void): () => void {
    this.subscribers.add(callback)
    return () => this.subscribers.delete(callback)
  }

  // 자체 쓰기 표시 (알림 방지)
  markInternalWrite(path: string): void {
    this.internalWrites.set(path, Date.now())
  }

  private fanOut(source: string): void {
    for (const sub of this.subscribers) sub(source)
  }

  initialize(config: WatcherConfig): void {
    const watcher = chokidar.watch(config.settingsFiles, {
      persistent: true,
      ignoreInitial: true,
      depth: 0,
      awaitWriteFinish: {
        stabilityThreshold: config.stabilityThreshold,
        pollInterval: 500,
      },
    })

    watcher.on('change', (path) => {
      // 자체 쓰기 확인
      const writeTime = this.internalWrites.get(path)
      if (writeTime && Date.now() - writeTime < 5000) {
        this.internalWrites.delete(path)
        return
      }

      // 대기 중 삭제 취소
      this.cancelPendingDeletion(path)

      const source = this.pathToSource(path)
      this.fanOut(source)
    })

    watcher.on('unlink', (path) => {
      // 삭제 유예
      const timer = setTimeout(() => {
        this.pendingDeletions.delete(path)
        this.fanOut(this.pathToSource(path))
      }, config.deletionGraceMs)
      this.pendingDeletions.set(path, timer)
    })

    watcher.on('add', (path) => {
      this.cancelPendingDeletion(path)
      this.fanOut(this.pathToSource(path))
    })
  }
}
```

---

## 5. 초기화 시퀀스 (Claude Code 패턴)

```typescript
// index.ts — 클라이언트 SDK 진입점

class ManagedSettingsClient {
  private settingsCache: SettingsCache<SettingsJson>
  private policyCache: SettingsCache<PolicyRestrictions>
  private fetcher: SettingsFetcher
  private watcher: SettingsWatcher
  private loadingPromise: Promise<void> | null = null

  constructor(config: ClientConfig) {
    this.settingsCache = new SettingsCache(config.settingsCachePath)
    this.policyCache = new SettingsCache(config.policyCachePath)
  }

  // Phase 1: 초기화 (빠르게, 블로킹 최소화)
  initialize(): void {
    // 자격 확인
    const eligible = this.checkEligibility()
    this.settingsCache.setEligibility(eligible)
    this.policyCache.setEligibility(eligible)

    if (!eligible) return

    // 로딩 Promise 생성 (30초 타임아웃)
    this.loadingPromise = this.createLoadingPromise(30_000)

    // 캐시에서 동기적으로 로드 (빠른 경로)
    const cached = this.settingsCache.getFromFile()
    if (cached) {
      this.loadingPromise.resolve()  // 즉시 해제
    }
  }

  // Phase 2: 비동기 로드 (백그라운드)
  async load(): Promise<void> {
    try {
      // 최신 설정 fetch
      await this.fetchAndApplySettings()
      await this.fetchAndApplyPolicies()

      // 백그라운드 폴링 시작
      this.startPolling()

      // 파일 감시 시작
      this.watcher.initialize(this.watcherConfig)
    } finally {
      this.loadingPromise?.resolve()  // fail-open
    }
  }

  // 설정 접근 (동기)
  getSettings(): SettingsJson {
    return mergeAllSettings(this.getAllSources())
  }

  // 정책 확인 (동기)
  isPolicyAllowed(policy: string): boolean {
    const restrictions = this.policyCache.getFromMemory()
                      || this.policyCache.getFromFile()
    if (!restrictions) return true  // fail-open
    return restrictions[policy]?.allowed ?? true
  }

  // 설정 로드 대기
  async waitForLoad(): Promise<void> {
    await this.loadingPromise
  }
}
```

---

## 6. 설정 스키마 설계 (재구현)

```typescript
// types.ts
import { z } from 'zod'

// Claude/Codex 공통 설정
const ToolSettingsSchema = z.object({
  // 모델 설정
  model: z.string().optional(),
  availableModels: z.array(z.string()).optional(),
  modelOverrides: z.record(z.string()).optional(),

  // 환경변수
  env: z.record(z.string()).optional(),

  // 권한
  permissions: z.object({
    allow: z.array(z.string()).optional(),
    deny: z.array(z.string()).optional(),
    defaultMode: z.enum(['allow', 'deny', 'ask']).optional(),
  }).optional(),

  // MCP 서버
  mcpServers: z.object({
    allowed: z.array(z.string()).optional(),
    denied: z.array(z.string()).optional(),
    enforceAllowlistOnly: z.boolean().optional(),
  }).optional(),

  // 훅
  hooks: z.record(z.unknown()).optional(),
  disableAllHooks: z.boolean().optional(),

  // 조직 제어
  forceLoginMethod: z.enum(['claudeai', 'console']).optional(),
  minimumVersion: z.string().optional(),
  companyAnnouncements: z.array(z.string()).optional(),
}).passthrough()  // 하위 호환을 위해 미지의 필드 보존

type ToolSettings = z.infer<typeof ToolSettingsSchema>

// 정책
const PolicyRestrictionsSchema = z.record(
  z.object({ allowed: z.boolean(), reason: z.string().optional() })
)

type PolicyRestrictions = z.infer<typeof PolicyRestrictionsSchema>
```

---

## 7. 보안 고려사항

### 7.1 위험 설정 분류 (Claude Code 차용)

```typescript
// security.ts
const DANGEROUS_SHELL_SETTINGS = [
  'apiKeyHelper',
  'awsAuthRefresh',
  'statusLine',
] as const

const SAFE_ENV_VARS = new Set([
  'ANTHROPIC_MODEL', 'ANTHROPIC_DEFAULT_MODEL',
  'AWS_REGION', 'VERTEX_REGION',
  // ... 안전한 변수만
])

function extractDangerousSettings(settings: ToolSettings) {
  return {
    shellSettings: pickDangerousShell(settings),
    unsafeEnvVars: pickUnsafeEnvVars(settings.env),
    hasHooks: !!settings.hooks && Object.keys(settings.hooks).length > 0,
  }
}

function hasDangerousChanges(old: ToolSettings | null, new_: ToolSettings): boolean {
  const oldDangerous = old ? extractDangerousSettings(old) : null
  const newDangerous = extractDangerousSettings(new_)

  if (!hasDangerousContent(newDangerous)) return false
  if (!oldDangerous) return true

  return JSON.stringify(oldDangerous) !== JSON.stringify(newDangerous)
}
```

### 7.2 환경변수 적용 2단계

```
1단계 (초기화 직후): 안전한 변수만
   → 모델 설정, 리전, 텔레메트리

2단계 (사용자 승인 후): 모든 변수
   → BASE_URL, 프록시, 인증 등 포함
```

### 7.3 파일 캐시 보안

```typescript
// 캐시 파일 권한: 소유자만 읽기/쓰기
writeFileSync(cachePath, data, { mode: 0o600 })
```

---

## 8. 구현 로드맵

### Phase 1: MVP (2주)

- [ ] 서버: Settings CRUD API + ETag 응답
- [ ] 서버: 기본 인증 (API 키)
- [ ] 클라이언트: Fetcher (재시도 + ETag)
- [ ] 클라이언트: 3계층 캐시
- [ ] 클라이언트: 설정 파일 로딩 + 병합
- [ ] 클라이언트: 기본 CLI 통합 (환경변수 적용)

### Phase 2: 안정성 (2주)

- [ ] 클라이언트: 백그라운드 폴링
- [ ] 클라이언트: 파일 감시 (chokidar)
- [ ] 클라이언트: Fail-open 패턴
- [ ] 클라이언트: Loading Promise + 타임아웃
- [ ] 서버: 설정 버전 관리 + 롤백
- [ ] 서버: 감사 로그

### Phase 3: 보안 (1주)

- [ ] 클라이언트: 위험 설정 탐지
- [ ] 클라이언트: 보안 승인 다이얼로그
- [ ] 클라이언트: 환경변수 2단계 적용
- [ ] 서버: 설정 스키마 검증

### Phase 4: 조직 관리 (2주)

- [ ] 서버: Policy Limits API
- [ ] 클라이언트: isPolicyAllowed() 동기 체크
- [ ] Admin Dashboard (Web UI)
- [ ] 조직 잠금 설정 (allowManagedOnly 계열)

### Phase 5: 확장 (지속)

- [ ] 다중 도구 지원 (Claude, Codex, 커스텀)
- [ ] 설정 템플릿
- [ ] 팀별/프로젝트별 설정 분기
- [ ] Webhook 알림 (설정 변경 시)
- [ ] SSO/SAML 통합

---

## 9. 기술 스택 제안

| 영역 | 기술 | 이유 |
|------|------|------|
| 서버 | Node.js + Fastify | Claude Code와 동일 생태계, 빠른 HTTP |
| DB | PostgreSQL | 버전 관리, JSON 지원, 감사 로그 |
| 스키마 검증 | Zod | Claude Code와 동일, 타입 안전 |
| 클라이언트 SDK | TypeScript | Claude/Codex 플러그인 호환 |
| 파일 감시 | chokidar | 검증된 크로스플랫폼 솔루션 |
| 캐시 | 파일 기반 JSON | 의존성 최소화, 오프라인 지원 |
| 인증 | API 키 + OAuth | 유연한 인증 |
| Admin UI | React + Vite | 관리 대시보드 |

---

## 10. 핵심 원칙 요약

Claude Code의 Managed Service에서 검증된 원칙:

1. **Cache-First, Async Refresh**: 캐시로 즉시 시작, 백그라운드에서 동기화
2. **Fail-Open**: 서버 장애가 사용자를 차단하지 않음
3. **ETag 효율성**: 변경 없으면 네트워크 비용 0
4. **계층적 병합**: 명확한 우선순위로 설정 충돌 해결
5. **보안 게이트**: 위험 설정은 사용자 승인 필수
6. **관찰 가능성**: 감사 로그, 버전 추적, 변경 알림
7. **점진적 적용**: 안전한 것 먼저, 위험한 것은 승인 후

---

> **관련 문서**:
> - [Part 1 - 전체 구조 및 핵심 개념](./01-overview.md)
> - [Part 2 - Remote Settings 서비스 상세 분석](./02-remote-settings-service.md)
> - [Part 3 - 설정 병합, 검증, 보안 시스템](./03-settings-merge-validation-security.md)
