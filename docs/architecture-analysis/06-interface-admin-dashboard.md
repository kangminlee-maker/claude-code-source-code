# Part 6: 인터페이스 및 관리자 화면 설계

---

## 1. Claude Code의 UI 패턴 분석

### 1.1 설정 UI 구조

Claude Code는 `/settings` 명령으로 4개 탭의 TUI(Terminal UI)를 제공한다:

```
┌─ Settings ──────────────────────────────────────────┐
│  [Status]  [Config]  [Usage]  [Gates]               │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Status: 시스템 진단, 버전, 세션, 모델, API 프로바이더    │
│  Config: 검색 가능한 설정 목록 (토글, 셀렉터, 커스텀)    │
│  Usage:  빌링 및 사용량 대시보드                        │
│  Gates:  기능 플래그 (내부용)                           │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### 1.2 관리 설정 표시 패턴

Claude Code가 조직 관리 설정을 사용자에게 보여주는 방식:

| 상황 | UI 패턴 |
|------|---------|
| 관리 설정으로 잠김 | "managed by a higher-priority configuration and cannot be changed locally" |
| 훅이 정책으로 제한 | "Hooks Restricted by Policy" 배너 |
| 권한 규칙이 관리됨 | "configured by managed settings — contact your system administrator" |
| 플러그인이 관리됨 | "Managed by your organization — contact your admin" |
| 채널 비활성화 | "Have an administrator set channelsEnabled: true in managed settings" |

### 1.3 다이얼로그 패턴 (44개 다이얼로그)

```typescript
// 공통 다이얼로그 구조
<Dialog
  title="제목"
  color="warning"  // error | warning | suggestion | success
  icon={figures.warning}
>
  <설명 텍스트>
  <Select
    options={[
      { label: "Yes, accept", value: "accept" },
      { label: "No, exit", value: "reject" },
    ]}
  />
</Dialog>
```

---

## 2. 재구현: CLI 인터페이스 설계 (msctl)

### 2.1 명령어 체계

```
msctl — Managed Settings Control CLI

기본 명령어:
  msctl init                    # 초기 설정 (서버 연결, 인증, 조직 선택)
  msctl sync                    # 수동 설정 동기화
  msctl status                  # 현재 상태 표시
  msctl settings                # 설정 뷰어 (TUI)

인증:
  msctl login                   # 로그인 (OAuth 또는 API 키)
  msctl logout                  # 로그아웃 + 토큰 삭제
  msctl whoami                  # 현재 사용자/조직 표시

설정 관리 (관리자 전용):
  msctl config get [key]        # 현재 적용 설정 조회
  msctl config set <key> <val>  # 로컬 설정 수정
  msctl config diff             # 로컬 vs 원격 설정 비교
  msctl config export           # 설정 내보내기

데몬:
  msctl daemon start            # 백그라운드 동기화 시작
  msctl daemon stop             # 동기화 중지
  msctl daemon status           # 데몬 상태

진단:
  msctl doctor                  # 연결/인증/캐시 상태 진단
  msctl audit                   # 로컬 감사 로그 조회
  msctl version                 # 버전 및 업데이트 확인
```

### 2.2 핵심 명령어 상세

#### `msctl init` — 초기 설정

```
$ msctl init

  ┌─ Managed Settings Setup ─────────────────────────┐
  │                                                    │
  │  Server URL: https://settings.company.com          │
  │                                                    │
  │  Authentication method:                            │
  │  > OAuth (Browser login)                           │
  │    API Key                                         │
  │                                                    │
  │  Opening browser for authentication...             │
  │  ✓ Authenticated as john@acme.com                  │
  │                                                    │
  │  Select organization:                              │
  │  > Acme Corp (org-abc123)                          │
  │    Beta Team (org-def456)                          │
  │                                                    │
  │  ✓ Connected to Acme Corp                          │
  │  ✓ Settings synced (version 12, checksum sha256:…) │
  │  ✓ 2 policy restrictions active                    │
  │                                                    │
  │  Settings will auto-sync every 60 minutes.         │
  │  Run 'msctl sync' for manual sync.                 │
  │                                                    │
  └────────────────────────────────────────────────────┘
```

#### `msctl status` — 상태 표시

```
$ msctl status

  ┌─ Managed Settings Status ────────────────────────┐
  │                                                    │
  │  Organization:  Acme Corp (org-abc123)             │
  │  User:          john@acme.com (member)             │
  │  Server:        https://settings.company.com ✓     │
  │                                                    │
  │  Settings:                                         │
  │    Version:     12                                 │
  │    Checksum:    sha256:a1b2c3...                   │
  │    Last sync:   2 minutes ago                      │
  │    Next sync:   in 58 minutes                      │
  │    Cache:       memory ✓  file ✓  etag ✓           │
  │                                                    │
  │  Policies:                                         │
  │    allow_remote_sessions:    ✓ allowed              │
  │    allow_product_feedback:   ✗ denied               │
  │    allow_bypass_mode:        ✓ allowed              │
  │                                                    │
  │  Daemon:       running (PID 12345)                 │
  │  Targets:      claude, codex                       │
  │                                                    │
  └────────────────────────────────────────────────────┘
```

#### `msctl settings` — 설정 뷰어 (TUI)

```
$ msctl settings

  ┌─ Settings Viewer ─────────────────────────────────┐
  │  [Effective]  [Sources]  [Policies]  [Audit]       │
  ├────────────────────────────────────────────────────┤
  │                                                     │
  │  Effective (병합 결과):                               │
  │                                                     │
  │  model:              claude-sonnet-4-6      [org]  │
  │  availableModels:    claude-sonnet-4-6,     [org]  │
  │                      claude-haiku-4-5              │
  │  env.AWS_REGION:     us-east-1              [org]  │
  │  env.ANTHROPIC_MODEL: claude-sonnet-4-6    [user] │
  │  permissions.defaultMode: ask               [org]  │
  │  permissions.deny:   Bash:rm -rf *          [org]  │
  │  minimumVersion:     1.5.0                  [org]  │
  │                                                     │
  │  [org] = 조직 관리 설정 (수정 불가)                    │
  │  [user] = 사용자 설정                                │
  │  [project] = 프로젝트 설정                            │
  │                                                     │
  └─────────────────────────────────────────────────────┘
```

#### `msctl doctor` — 진단

```
$ msctl doctor

  ┌─ Diagnostics ─────────────────────────────────────┐
  │                                                    │
  │  ✓ Config file:     ~/.managed-settings/config.json│
  │  ✓ Server reachable: https://settings.company.com  │
  │  ✓ Authentication:   OAuth token valid (exp: 2h)   │
  │  ✓ Organization:     Acme Corp (org-abc123)        │
  │  ✓ Settings cache:   v12, 3 minutes old            │
  │  ✓ Policy cache:     2 restrictions, 3 minutes old │
  │  ✓ Daemon:           running (PID 12345)           │
  │                                                    │
  │  Target integration:                               │
  │  ✓ Claude Code:                                    │
  │    /etc/claude-code/managed-settings.json exists   │
  │    Last modified: 3 minutes ago                    │
  │  ✗ Codex:                                          │
  │    ~/.codex/managed-settings.json NOT FOUND        │
  │    Run 'msctl target add codex' to configure       │
  │                                                    │
  └────────────────────────────────────────────────────┘
```

---

## 3. Admin Dashboard (Web UI) 설계

### 3.1 화면 구조

```
┌─────────────────────────────────────────────────────────────┐
│  [Logo] Managed Settings          Acme Corp    john@acme ▾  │
├────────┬────────────────────────────────────────────────────┤
│        │                                                     │
│  Nav   │  Main Content Area                                  │
│        │                                                     │
│  ┌──┐  │                                                     │
│  │📊│  │                                                     │
│  │Da│  │                                                     │
│  │sh│  │                                                     │
│  └──┘  │                                                     │
│  ┌──┐  │                                                     │
│  │⚙│  │                                                     │
│  │Se│  │                                                     │
│  │tt│  │                                                     │
│  └──┘  │                                                     │
│  ┌──┐  │                                                     │
│  │🔒│  │                                                     │
│  │Po│  │                                                     │
│  │li│  │                                                     │
│  └──┘  │                                                     │
│  ┌──┐  │                                                     │
│  │👥│  │                                                     │
│  │Me│  │                                                     │
│  │mb│  │                                                     │
│  └──┘  │                                                     │
│  ┌──┐  │                                                     │
│  │📋│  │                                                     │
│  │Au│  │                                                     │
│  │di│  │                                                     │
│  └──┘  │                                                     │
│        │                                                     │
└────────┴────────────────────────────────────────────────────┘
```

### 3.2 화면별 상세 설계

#### Dashboard (대시보드)

```
┌─ Dashboard ─────────────────────────────────────────────────┐
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Members      │  │ Settings     │  │ Policy       │      │
│  │     47       │  │   v12        │  │  2 active    │      │
│  │ active users │  │ latest ver.  │  │ restrictions │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                              │
│  Recent Activity                                             │
│  ─────────────────────────────────────────────────           │
│  10:30  admin@acme.com   Updated settings (v11 → v12)       │
│  09:15  admin@acme.com   Changed policy: deny remote_sessions│
│  08:00  john@acme.com    Synced settings v11                 │
│  07:30  jane@acme.com    Rejected dangerous settings         │
│                                                              │
│  Sync Status                                                 │
│  ─────────────────────────────────────────────────           │
│  ██████████████████████░░  47/50 members synced (94%)       │
│                                                              │
│  3 members pending:                                          │
│    bob@acme (last seen: 2 days ago)                         │
│    alice@acme (version: v10, outdated)                      │
│    dave@acme (never synced)                                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Settings Editor (설정 편집기)

```
┌─ Settings Editor ────────────── v12 (current) ──────────────┐
│                                                              │
│  [Editor]  [JSON]  [History]  [Diff]                        │
│                                                              │
│  ┌─ Model & Inference ─────────────────────────────────┐    │
│  │                                                      │    │
│  │  Default Model:    [claude-sonnet-4-6        ▾]    │    │
│  │  Available Models: [claude-sonnet-4-6 ✕]          │    │
│  │                    [claude-haiku-4-5 ✕]           │    │
│  │                    [+ Add model]                    │    │
│  │  Fast Mode:        [○ On  ● Off]                   │    │
│  │  Effort Level:     [low | medium | ●high | max]    │    │
│  │                                                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─ Environment Variables ─────────────────────────────┐    │
│  │                                                      │    │
│  │  Key                  Value              ⚠ Status   │    │
│  │  ─────────────────────────────────────────────────   │    │
│  │  AWS_REGION           us-east-1          safe       │    │
│  │  ANTHROPIC_BASE_URL   https://proxy.co   ⚠ dangerous│    │
│  │  HTTP_PROXY           http://proxy:8080  ⚠ dangerous│    │
│  │                                                      │    │
│  │  ⚠ 2 dangerous variables require user approval      │    │
│  │  [+ Add Variable]                                    │    │
│  │                                                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─ Permissions ───────────────────────────────────────┐    │
│  │                                                      │    │
│  │  Default Mode:  [allow | ●ask | deny]               │    │
│  │                                                      │    │
│  │  Allow Rules:                                        │    │
│  │    Bash:git*                            [✕ Remove]  │    │
│  │    Bash:npm install                     [✕ Remove]  │    │
│  │    [+ Add Rule]                                      │    │
│  │                                                      │    │
│  │  Deny Rules:                                         │    │
│  │    Bash:rm -rf *                        [✕ Remove]  │    │
│  │    Bash:curl * | bash                   [✕ Remove]  │    │
│  │    [+ Add Rule]                                      │    │
│  │                                                      │    │
│  │  ☐ allowManagedPermissionRulesOnly                   │    │
│  │    (사용자 규칙 무시, 관리 설정만 적용)                  │    │
│  │                                                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌─ Organization Controls ─────────────────────────────┐    │
│  │                                                      │    │
│  │  ☐ allowManagedHooksOnly                             │    │
│  │  ☐ allowManagedMcpServersOnly                        │    │
│  │  ☑ forceLoginMethod: claudeai                        │    │
│  │  Minimum Version: [1.5.0          ]                  │    │
│  │                                                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
│              [Save as Draft]  [Publish v13]                  │
│                                                              │
│  ⚠ Warning: This will push settings to 47 active members.  │
│  Changes will apply within 60 minutes (next poll cycle).    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Settings History (버전 히스토리)

```
┌─ Settings History ──────────────────────────────────────────┐
│                                                              │
│  Ver │ Date            │ Author         │ Changes │ Action  │
│  ────┼─────────────────┼────────────────┼─────────┼─────────│
│  v12 │ 2026-04-05 10:30│ admin@acme.com │ +3 -1   │ current │
│  v11 │ 2026-04-03 14:20│ admin@acme.com │ +1 -0   │ [diff]  │
│  v10 │ 2026-03-28 09:00│ cto@acme.com   │ +5 -2   │ [diff]  │
│  v9  │ 2026-03-15 11:45│ admin@acme.com │ +2 -1   │ [diff]  │
│                                                              │
│  ┌─ v12 Changes (diff with v11) ──────────────────────┐     │
│  │                                                     │     │
│  │  + env.HTTP_PROXY: "http://proxy:8080"             │     │
│  │  + permissions.deny: ["Bash:curl * | bash"]        │     │
│  │  + availableModels: ["claude-haiku-4-5"]          │     │
│  │  - env.OLD_VAR: "removed"                          │     │
│  │                                                     │     │
│  │          [Rollback to v11]  [Export v12]            │     │
│  │                                                     │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Policy Manager (정책 관리)

```
┌─ Policy Manager ────────────────────────────────────────────┐
│                                                              │
│  Feature Restrictions                                        │
│  ──────────────────────────────────────────────────          │
│                                                              │
│  Policy                    │ Status  │ Reason                │
│  ──────────────────────────┼─────────┼──────────────────────│
│  allow_remote_sessions     │ ✗ Denied│ Security compliance  │
│  allow_product_feedback    │ ✓ Allow │                      │
│  allow_bypass_mode         │ ✗ Denied│ HIPAA requirement    │
│  allow_fast_mode           │ ✓ Allow │                      │
│  allow_plugin_install      │ ✗ Denied│ Supply chain risk    │
│  allow_custom_mcp_servers  │ ✓ Allow │                      │
│                                                              │
│  [+ Add Policy]                                              │
│                                                              │
│  ┌─ Policy Templates ─────────────────────────────────┐     │
│  │  [HIPAA Compliant]  [SOC2 Baseline]  [Restrictive] │     │
│  │  [Permissive]       [Custom...]                     │     │
│  └─────────────────────────────────────────────────────┘     │
│                                                              │
│  Policy changes take effect on next client sync.             │
│                                                              │
│                                    [Save Policies]           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Members (멤버 관리)

```
┌─ Members ───────────────────────────────────────────────────┐
│                                                              │
│  [Search members...]                  [Invite Member]        │
│                                                              │
│  Name            │ Email          │ Role   │ Sync   │ Ver  │
│  ────────────────┼────────────────┼────────┼────────┼──────│
│  John Smith      │ john@acme.com  │ admin  │ 2m ago │ v12  │
│  Jane Doe        │ jane@acme.com  │ admin  │ 5m ago │ v12  │
│  Bob Wilson      │ bob@acme.com   │ member │ 2d ago │ v11  │
│  Alice Chen      │ alice@acme.com │ member │ 1h ago │ v12  │
│  Dave Kim        │ dave@acme.com  │ viewer │ never  │  -   │
│                                                              │
│  ─────────────────────────────────────────────────           │
│  Total: 5 members  │  4 synced  │  1 never synced            │
│                                                              │
│  ┌─ Member Detail: Bob Wilson ─────────────────────────┐    │
│  │                                                      │    │
│  │  Email:       bob@acme.com                           │    │
│  │  Role:        member  [Change ▾]                     │    │
│  │  Joined:      2026-01-15                             │    │
│  │  Last Sync:   2 days ago                             │    │
│  │  Settings:    v11 (outdated, current: v12)           │    │
│  │  Client:      msctl v1.2.0                           │    │
│  │  OS:          macOS 15.2                             │    │
│  │                                                      │    │
│  │  Recent Activity:                                    │    │
│  │    04-03 Synced v11                                  │    │
│  │    04-01 Approved dangerous settings                 │    │
│  │    03-28 Initial setup                               │    │
│  │                                                      │    │
│  │  [Remove Member]  [Resend Invite]  [Force Sync]     │    │
│  │                                                      │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

#### Audit Log (감사 로그)

```
┌─ Audit Log ─────────────────────────────────────────────────┐
│                                                              │
│  Filter: [All actions ▾] [All users ▾] [Last 30 days ▾]    │
│                                                              │
│  Time            │ Actor          │ Action         │ Detail  │
│  ────────────────┼────────────────┼────────────────┼─────────│
│  04-05 10:30:12  │ admin@acme.com │ settings.update│ v11→v12 │
│  04-05 10:28:05  │ admin@acme.com │ settings.draft │ draft   │
│  04-05 09:15:33  │ admin@acme.com │ policy.update  │ +1 deny │
│  04-04 22:10:00  │ john@acme.com  │ settings.sync  │ v11 ✓   │
│  04-04 21:55:00  │ jane@acme.com  │ security.reject│ v11 ✗   │
│  04-04 18:30:00  │ bob@acme.com   │ auth.login     │ OAuth   │
│  04-03 14:20:00  │ admin@acme.com │ settings.update│ v10→v11 │
│  04-03 14:18:00  │ admin@acme.com │ member.invite  │ dave@   │
│                                                              │
│  ┌─ Detail: settings.update (v11→v12) ─────────────────┐   │
│  │                                                      │   │
│  │  Actor:     admin@acme.com                           │   │
│  │  IP:        203.0.113.42                             │   │
│  │  Timestamp: 2026-04-05T10:30:12Z                     │   │
│  │                                                      │   │
│  │  Changes:                                            │   │
│  │    + env.HTTP_PROXY = "http://proxy:8080"           │   │
│  │    + permissions.deny += "Bash:curl * | bash"       │   │
│  │    - env.OLD_VAR (removed)                          │   │
│  │                                                      │   │
│  │  Impact: 47 members will receive this update         │   │
│  │                                                      │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  [Export CSV]  [Export JSON]               Page 1 of 12 [>] │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. API 응답에서의 역할 기반 데이터 필터링

```typescript
// 관리자 → 전체 설정 + 멤버 관리 + 감사 로그
GET /api/orgs/{orgId}/settings          → 200 (전체)
GET /api/orgs/{orgId}/members           → 200 (전체)
GET /api/orgs/{orgId}/audit-log         → 200 (전체)
PUT /api/orgs/{orgId}/settings          → 200 (수정 가능)

// 일반 멤버 → 자기 설정만 + 읽기 전용
GET /api/orgs/{orgId}/settings          → 200 (읽기 전용)
GET /api/orgs/{orgId}/members           → 403 Forbidden
GET /api/orgs/{orgId}/audit-log         → 403 Forbidden
PUT /api/orgs/{orgId}/settings          → 403 Forbidden

// 뷰어 → 설정 조회만
GET /api/orgs/{orgId}/settings          → 200 (읽기 전용)
PUT /api/orgs/{orgId}/settings          → 403 Forbidden
```

---

> **다음 문서**: [Part 7 - 권한 설계](./07-permission-design.md)
