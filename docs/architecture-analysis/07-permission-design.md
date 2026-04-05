# Part 7: 권한 설계

---

## 1. Claude Code의 권한 체계 분석

### 1.1 권한 모드 (Permission Modes)

```typescript
type PermissionMode =
  | 'acceptEdits'        // 파일 변경만 확인
  | 'bypassPermissions'  // 모든 것 자동 허용 (위험)
  | 'default'            // 도구별 표준 프롬프팅
  | 'dontAsk'            // 모든 것 자동 거부
  | 'plan'               // 분석 전용 (실행 없음)
  | 'auto'               // ML 분류기 기반 자동 판단
```

### 1.2 권한 규칙 구조

```typescript
type PermissionRule = {
  source: SettingSource | 'cliArg' | 'command' | 'session'
  ruleBehavior: 'allow' | 'deny' | 'ask'
  ruleValue: {
    toolName: string       // 'Bash', 'FileWrite', 'WebFetch', ...
    ruleContent?: string   // 'npm install', '/tmp/**', 'git*'
  }
}

// 규칙 문법 예시:
// "Bash"              → 모든 Bash 명령 허용/거부
// "Bash:npm install"  → 특정 명령만
// "Bash:git*"         → 와일드카드
// "FileWrite:/tmp/**" → glob 패턴
```

### 1.3 권한 규칙 평가 순서

```
1. policySettings   (조직 관리 — 최고 우선순위)
2. flagSettings     (CLI 플래그)
3. userSettings     (사용자 설정)
4. projectSettings  (프로젝트 설정)
5. localSettings    (로컬 설정)
6. cliArg           (실행 인자)
7. command          (대화 중 /config)
8. session          (세션 내 임시)
```

**매칭 시 즉시 반환** — 먼저 매칭된 규칙이 승리.

### 1.4 조직 잠금 메커니즘

```typescript
// policySettings에서 설정 가능:
allowManagedPermissionRulesOnly: true   // 사용자 규칙 무시
allowManagedHooksOnly: true             // 관리 훅만 실행
allowManagedMcpServersOnly: true        // 관리 MCP만
disableBypassPermissionsMode: 'disable' // 바이패스 모드 차단
disableAutoMode: 'disable'              // 자동 모드 차단
```

---

## 2. 재구현: 2계층 권한 모델

### 2.1 전체 구조

```
┌────────────��────────────────────────────────��────────────────┐
│                    권한 모델 개요                               │
├──────────────────────���─────────────────────────��─────────────┤
│                                                               │
│  계층 1: 서비스 접근 권한 (누가 무엇을 할 수 있는가)              │
│  ─────────────────���───────────────────────────────────        │
│  서버 API에 대한 접근 제어. RBAC 기반.                          │
│                                                               ���
│  계층 2: 도구 실행 권한 (CLI에서 어떤 도구를 허용하는가)           │
│  ─────────────────────────────────────────────────────        │
│  Claude/Codex의 도구 실행에 대한 규칙 기반 제어.                 │
│  조직 관리자가 정의 → 클라이언트에 배포 → 자동 적용.             │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 계층 1: 서비스 접근 권한 (RBAC)

#### 역할 정의

```typescript
type OrgRole = 'owner' | 'admin' | 'member' | 'viewer'

const ROLE_HIERARCHY: Record<OrgRole, number> = {
  owner: 40,    // 조직 소유자 — 모든 권한 + 조직 삭제
  admin: 30,    // 관리자 — 설정/정책/멤버 관리
  member: 20,   // 멤버 — 설정 수신 + 자기 상태 보고
  viewer: 10,   // 뷰어 — 읽기 전용
}
```

#### 권한 매트릭스

```
작업                      │ Owner │ Admin │ Member │ Viewer
─────────────────���────────┼───────┼───────┼────────┼───────
조직 삭제                  │  ✓    │       │        │
조직 설정 변경             │  ✓    │  ✓    │        │
멤버 초대/제거             │  ✓    │  ✓    │        │
역할 변경                  │  ✓    │  ✓*   │        │
설정 게시 (publish)        │  ✓    │  ✓    │        │
정책 변경                  │  ✓    │  ✓    │        │
감사 로그 조회             │  ✓    │  ✓    │        │
설정 히스토리 조회          │  ✓    │  ✓    │  ✓     │  ✓
설정 동기화 (fetch)        │  ✓    │  ✓    │  ✓     │  ✓
정책 동기화 (fetch)        │  ✓    │  ✓    │  ✓     │  ✓
자기 프로필 조회            │  ✓    │  ✓    │  ✓     │  ✓
멤버 목록 조회             │  ✓    │  ✓    │        │

* Admin은 Owner 역할을 부여할 수 없음
```

#### 데이터 모델

```typescript
interface OrgMember {
  id: string
  orgId: string
  userId: string
  role: OrgRole
  invitedBy: string
  joinedAt: Date
  lastSyncAt: Date | null
  lastSyncVersion: number | null
  clientVersion: string | null
  clientOS: string | null
  status: 'active' | 'invited' | 'suspended'
}

interface Invitation {
  id: string
  orgId: string
  email: string
  role: OrgRole
  invitedBy: string
  createdAt: Date
  expiresAt: Date
  acceptedAt: Date | null
  status: 'pending' | 'accepted' | 'expired' | 'revoked'
}
```

#### API 권한 미들웨어

```typescript
// 미들웨어 체인
function requireAuth(req, res, next) {
  // 1. 토큰 검증 (JWT 또는 API 키)
  const user = verifyToken(req.headers.authorization)
  if (!user) return res.status(401).json({ error: 'Unauthorized' })
  req.user = user
  next()
}

function requireRole(minRole: OrgRole) {
  return async (req, res, next) => {
    const { orgId } = req.params
    const member = await db.orgMembers.find({ orgId, userId: req.user.id })

    if (!member) return res.status(403).json({ error: 'Not a member' })
    if (member.status !== 'active') return res.status(403).json({ error: 'Account suspended' })
    if (ROLE_HIERARCHY[member.role] < ROLE_HIERARCHY[minRole]) {
      return res.status(403).json({ error: 'Insufficient permissions' })
    }

    req.member = member
    next()
  }
}

// 라우트 적용
router.get('/orgs/:orgId/settings',    requireAuth, requireRole('viewer'),  getSettings)
router.put('/orgs/:orgId/settings',    requireAuth, requireRole('admin'),   updateSettings)
router.get('/orgs/:orgId/members',     requireAuth, requireRole('admin'),   listMembers)
router.post('/orgs/:orgId/members',    requireAuth, requireRole('admin'),   inviteMember)
router.delete('/orgs/:orgId/members/:id', requireAuth, requireRole('admin'), removeMember)
router.get('/orgs/:orgId/audit-log',   requireAuth, requireRole('admin'),   getAuditLog)
router.put('/orgs/:orgId/policies',    requireAuth, requireRole('admin'),   updatePolicies)
router.delete('/orgs/:orgId',          requireAuth, requireRole('owner'),   deleteOrg)
```

---

### 2.3 계층 2: 도구 실행 권한 (Tool Permission Rules)

관리자가 Admin Dashboard에서 정의 → API로 배포 → 클라이언트에서 적용

#### 규칙 스키마

```typescript
interface ToolPermissionConfig {
  // 권한 모드 강제
  permissions: {
    defaultMode?: 'allow' | 'deny' | 'ask'
    allow?: string[]    // 허용 규칙
    deny?: string[]     // 거부 규칙
    ask?: string[]      // 항상 사용자에게 묻기

    // 잠금 설정
    disableBypassPermissionsMode?: 'disable'
    disableAutoMode?: 'disable'
    additionalDirectories?: string[]
  }

  // 조직 잠금
  allowManagedPermissionRulesOnly?: boolean
  allowManagedHooksOnly?: boolean
  allowManagedMcpServersOnly?: boolean
}
```

#### 규칙 문법

```
형식: <ToolName>[:<Pattern>]

ToolName:
  Bash           — 셸 명령 실행
  FileWrite      — 파일 쓰기
  FileEdit       — 파일 편집
  WebFetch       — URL 접근
  McpTool        — MCP 도구 호출
  Skill          — 스킬 실행
  NotebookEdit   — 주피터 노트북 편집

Pattern (선택):
  구체적 명령: "npm install"
  와일드카드:  "git*"
  Glob 경로:  "/tmp/**", "src/**/*.ts"
  정규식:     (미지원 — 단순하게 유지)

예시:
  "Bash:git*"             → git으로 시작하는 모든 bash 명령 허용
  "Bash:npm install"      → npm install만 허용
  "Bash:rm -rf *"         → rm -rf * 거부
  "FileWrite:/tmp/**"     → /tmp 하위 쓰기 허용
  "WebFetch:*.company.com" → 사내 URL만 허용
  "Bash"                   → 모든 bash 명령 (주의: 광범위)
```

#### 클라이언트 측 규칙 평가

```typescript
interface PermissionDecision {
  behavior: 'allow' | 'deny' | 'ask'
  source: string           // 어떤 소스의 어떤 규칙이 매칭됐는가
  rule?: string            // 매칭된 규칙
  message?: string         // deny/ask 시 사용자에게 보여줄 메시지
}

function evaluatePermission(
  toolName: string,
  toolInput: string,
  rules: PermissionRule[],
): PermissionDecision {
  // 우선순위 순서로 규칙 순회
  for (const rule of rules) {
    if (matchesRule(toolName, toolInput, rule)) {
      return {
        behavior: rule.behavior,
        source: rule.source,
        rule: `${rule.toolName}:${rule.pattern}`,
      }
    }
  }

  // 매칭 규칙 없음 → defaultMode 사용
  return {
    behavior: getDefaultMode(),
    source: 'defaultMode',
  }
}

function matchesRule(
  toolName: string,
  toolInput: string,
  rule: PermissionRule,
): boolean {
  // 도구 이름 매칭
  if (rule.toolName !== toolName) return false

  // 패턴 없으면 도구 전체 매칭
  if (!rule.pattern) return true

  // 와일드카드 매칭
  return globMatch(toolInput, rule.pattern)
}
```

---

### 2.4 인증 시스템

#### 인증 방식

```
┌────────────────────────────────────────��────────────────────┐
│                    인증 방식 3가지                            │
├──────────────���──────────────────────────────────────────────┤
│                                                              │
│  1. API 키 (서비스 간 통신, CI/CD)                           │
│     Header: X-API-Key: msk-abc123...                        │
│     특징: 만료 없음, 관리자가 발급/폐기                        │
│                                                              ���
│  2. OAuth 2.0 + PKCE (사용자 대화형)                         │
│     Flow: 브라우저 → 인증 → 콜백 → 토큰                      │
│     특징: 자동 갱신, 보안 저장소, 사용자 식별                   │
│                                                              │
│  3. SSO/SAML (기업 통합, Phase 5)                            │
│     Flow: IdP → SAML Assertion → 토큰                       │
│     특징: 기존 기업 인증 체계 연동                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### OAuth 흐름 상세

```
클라이언트 (msctl login)
│
├─ 1. PKCE 쌍 생성
│     code_verifier = random(128)
│     code_challenge = SHA256(code_verifier)
│
├─ 2. 브라우저 열기
│     GET /oauth/authorize
│       ?client_id=msctl
│       &response_type=code
│       &code_challenge={challenge}
│       &code_challenge_method=S256
│       &redirect_uri=http://localhost:{port}/callback
│       &scope=settings:read settings:sync profile:read
│       &state={random}
│
├─ 3. 사용자 인증 (서버 측)
│     └─ 로그인 → 조직 선택 → 동의
│
├─ 4. 콜백 수신
│     http://localhost:{port}/callback?code={auth_code}&state={state}
│
├─ 5. 토큰 교환
│     POST /oauth/token
│     { grant_type: authorization_code, code, code_verifier, ... }
│     → { access_token, refresh_token, expires_in, scope }
│
└─ 6. 토큰 저장
      ├─ macOS: Keychain
      ├─ Windows: Credential Manager
      └─ Linux: Secret Service (또는 파일, mode 0o600)
```

#### 토큰 관리

```typescript
interface AuthTokens {
  accessToken: string
  refreshToken: string
  expiresAt: number          // Unix timestamp
  scope: string[]
  orgId: string
  userId: string
}

class TokenManager {
  private tokens: AuthTokens | null = null
  private refreshPromise: Promise<AuthTokens> | null = null

  async getValidToken(): Promise<string> {
    if (!this.tokens) throw new Error('Not authenticated')

    // 만료 5분 전에 미리 갱신
    if (this.tokens.expiresAt - Date.now() < 5 * 60 * 1000) {
      await this.refresh()
    }

    return this.tokens.accessToken
  }

  private async refresh(): Promise<void> {
    // 중복 갱신 방지 (동시 요청 시)
    if (this.refreshPromise) {
      await this.refreshPromise
      return
    }

    this.refreshPromise = this.doRefresh()
    try {
      this.tokens = await this.refreshPromise
      await this.saveToSecureStorage(this.tokens)
    } finally {
      this.refreshPromise = null
    }
  }
}
```

---

### 2.5 API 키 관리

#### 키 타입

```typescript
type ApiKeyType = 'admin' | 'member' | 'service'

interface ApiKey {
  id: string
  orgId: string
  keyPrefix: string      // "msk-" + 처음 8자 (표시용)
  keyHash: string        // SHA256(fullKey)
  type: ApiKeyType
  name: string           // "CI/CD Pipeline", "Jenkins", etc.
  permissions: string[]  // ['settings:read', 'settings:sync']
  createdBy: string
  createdAt: Date
  lastUsedAt: Date | null
  expiresAt: Date | null // null = 만료 없음
  status: 'active' | 'revoked'
}
```

#### 키 발급 흐름

```
Admin Dashboard → API Keys 페이지

  ┌─ Create API Key ──────────────────────────────────────┐
  │                                                        │
  │  Name:        [CI/CD Pipeline            ]             │
  │  Type:        [● Service  ○ Member  ○ Admin]          │
  │  Permissions: [☑ settings:read                         │
  │                ☑ settings:sync                         │
  │                ☐ settings:write                         │
  │                ☐ members:manage                         │
  │                ☐ audit:read]                            │
  │  Expires:     [○ Never  ● 90 days  ○ Custom]          │
  │                                                        │
  │                                    [Create Key]        │
  │                                                        │
  │  ⚠ Key will only be shown once:                       │
  │  msk-a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0        │
  │  [Copy to clipboard]                                   │
  │                                                        │
  └────────────────────────────────────────────────────────┘
```

#### 키 권한 범위 (Scopes)

```typescript
const SCOPES = {
  // 설정
  'settings:read':   '설정 조회',
  'settings:sync':   '설정 동기화 (fetch only)',
  'settings:write':  '설정 수정/게시',

  // 정책
  'policies:read':   '정책 조회',
  'policies:sync':   '정책 동기화',
  'policies:write':  '정책 수정',

  // 멤버
  'members:read':    '멤버 목록 조회',
  'members:manage':  '멤버 초대/제거/역할 변경',

  // 감사
  'audit:read':      '감사 로그 조회',

  // 프로필
  'profile:read':    '자기 프로필 조회',
}

// 역할별 기본 범위
const DEFAULT_SCOPES: Record<ApiKeyType, string[]> = {
  service: ['settings:sync', 'policies:sync'],
  member:  ['settings:read', 'settings:sync', 'policies:sync', 'profile:read'],
  admin:   Object.keys(SCOPES),  // 전체
}
```

---

## 3. 보안 정책

### 3.1 위험 설정 승인 흐름

```
관리자가 위험 설정 포함하여 게시
  │
  ▼
서버: 설정에 dangerousSettings 플래그 추가
  │
  ▼
클라이언트 fetch 시:
  ├─ extractDangerousSettings(newSettings)
  ├─ hasDangerousSettingsChanged(cached, new)?
  │   ├─ NO → 자동 적용
  │   └─ YES → 보안 다이얼로그
  │
  └─ 보안 다이얼로그:
      "Your organization has configured settings that could
       allow execution of arbitrary code or interception of
       your prompts and responses."

      Dangerous settings:
        - env.ANTHROPIC_BASE_URL (server redirect)
        - env.HTTP_PROXY (traffic interception)
        - hooks (arbitrary code execution)

      [Yes, I trust these settings]  [No, exit]
```

### 3.2 감사 추적 (Audit Trail)

모든 중요 작업을 기록:

```typescript
interface AuditEvent {
  id: string
  orgId: string
  actorId: string
  actorEmail: string
  actorRole: OrgRole
  action: AuditAction
  resource: string       // 'settings', 'policy', 'member', 'apikey'
  resourceId?: string
  metadata: {
    ip?: string
    userAgent?: string
    changes?: object     // diff
    reason?: string
  }
  createdAt: Date
}

type AuditAction =
  // 설정
  | 'settings.view'
  | 'settings.update'
  | 'settings.rollback'
  | 'settings.publish'
  // 정책
  | 'policy.view'
  | 'policy.update'
  // 멤버
  | 'member.invite'
  | 'member.remove'
  | 'member.role_change'
  | 'member.suspend'
  // 인증
  | 'auth.login'
  | 'auth.logout'
  | 'auth.token_refresh'
  // 클라이언트
  | 'client.sync'
  | 'client.security_approve'
  | 'client.security_reject'
  // API 키
  | 'apikey.create'
  | 'apikey.revoke'
```

### 3.3 세션 보안

```typescript
// JWT 페이로드
interface JWTPayload {
  sub: string          // userId
  org: string          // orgId
  role: OrgRole        // 역할
  scopes: string[]     // 권한 범위
  iat: number          // 발급 시간
  exp: number          // 만료 시간 (1시간)
  jti: string          // JWT ID (재사용 방지)
}

// Refresh Token
interface RefreshToken {
  token: string        // 랜덤 256비트
  userId: string
  orgId: string
  expiresAt: Date      // 30일
  family: string       // 토큰 체인 추적 (rotate 시)
  usedAt: Date | null
}

// Refresh Token Rotation
// - 사용된 refresh token은 즉시 무효화
// - 같은 family의 이전 토큰이 재사용되면 → 전체 family 무효화 (탈취 감지)
```

---

## 4. 전체 권한 흐름 요약

```
┌─────────────────────────────────────────────────────────��───┐
│                                                              │
│  Admin Dashboard                                             │
│  ├─ OAuth 로그인 → JWT (role: admin)                         │
│  ├─ 설정 편집 → requireRole('admin') 체크                    │
│  ├─ 게시 → 감사 로그 기록                                    │
│  └─ 멤버 관리 → 역할 기반 접근 제어                            │
│                                                              │
│  ──────────────────────── API ────────────────────────────   │
│                                                              ���
│  Client (msctl / SDK)                                        │
│  ├─ OAuth 또는 API 키 인증                                   │
│  ├─ settings:sync 범위로 설정 fetch                          │
│  ├─ 위험 설정 변경 시 → 보안 다이얼로그                        │
│  ├─ 도구 실행 권한 규칙 적용                                  │
│  │   ├─ policySettings 규칙 (최고 우선순위)                   │
│  │   ├─ userSettings 규칙                                    │
│  │   └─ defaultMode 폴백                                     │
│  └─ 동기화 결과 보고 (버전, 타임스탬프)                        │
│                                                              │
│  ──────────────────────── 감사 ─────────────────��─────────   │
│                                                              │
│  모든 작업 → AuditLog 기록                                   │
│  ├─ 누가 (actorId, email, role)                              │
│  ├─ 무엇을 (action, resource)                                │
│  ├─ 언제 (timestamp)                                         │
│  └─ 어디서 (IP, userAgent)                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. 구현 우선순위

```
Phase 1 (MVP):
  ✓ API 키 인증 (서비스 간 통신)
  ✓ 기본 RBAC (admin/member 2역할)
  ✓ 설정 읽기/쓰기 권한 분리
  ✓ 감사 로그 (기본)

Phase 2 (안정화):
  ✓ OAuth 2.0 + PKCE
  ✓ 4역할 RBAC (owner/admin/member/viewer)
  ✓ 토큰 갱신 + 보안 저장
  ✓ 도구 실행 규칙 배포

Phase 3 (보안 강화):
  ✓ Refresh Token Rotation
  ✓ 위험 설정 보안 다이얼로그
  ✓ API 키 범위 (scopes) 세분화
  ✓ 감사 로그 상세화

Phase 4 (기업):
  ✓ SSO/SAML 통합
  ✓ 조직 잠금 메커니즘 (allowManagedOnly 계열)
  ✓ IP 허용 목록
  ✓ 세션 관리 (강제 로그아웃)
```

---

> **관련 문서**:
> - [Part 1 - 전체 구조](./01-overview.md)
> - [Part 4 - 재구현 가이드](./04-reimplementation-guide.md)
> - [Part 5 - 설치 및 배포](./05-installation-distribution.md)
> - [Part 6 - 인터페이스 및 관리자 화면](./06-interface-admin-dashboard.md)
