# Part 5: 설치 방식 및 배포 구조

---

## 1. Claude Code의 설치 체계 분석

Claude Code는 **4가지 설치 방식**을 지원하며, 각각의 업데이트 경로가 다르다:

```
설치 방식           저장 위치                              업데이트 방법
──────────────────────────────────────────────────────────────────────
native (권장)       ~/.local/share/claude/versions/       GCS 버킷 직접 다운로드
npm-local           ~/.claude/local/node_modules/         npm update
npm-global          시스템 npm prefix                      npm install -g
package-manager     Homebrew/winget/apk/deb 등            시스템 패키지 매니저
```

### Native Installer 상세

```
~/.local/share/claude/
├── versions/
│   ├── claude-code-1.2.3/      # 버전별 디렉토리
│   │   └── cli.js              # 실행 바이너리
│   └── claude-code-1.2.4/
├── current -> versions/claude-code-1.2.4/   # 심볼릭 링크
└── update.lock                 # PID 기반 락 파일 (7일 타임아웃)

~/.local/bin/claude             # PATH에 노출되는 실행 파일
```

- **버전 보존**: 최근 2개 버전만 유지
- **멀티 프로세스 안전**: PID 락 파일로 동시 업데이트 방지
- **셸 통합**: `.bashrc`, `.zshrc` 등에 PATH 자동 추가

### 자동 업데이트 흐름

```
CLI 시작
  │
  ├─ 현재 버전 확인 (MACRO.VERSION)
  ├─ 최신 버전 조회
  │   ├─ GCS 버킷 (native)
  │   └─ npm registry (npm 설치)
  │
  ├─ minimumVersion 확인 (관리 설정)
  │   └─ 현재 < minimum → 강제 업데이트
  │
  ├─ maxVersion 확인 (서버 킬 스위치)
  │   └─ 인시던트 시 업데이트 일시 중단
  │
  └─ 업데이트 채널: 'latest' | 'stable'
      └─ autoUpdatesChannel 설정으로 제어
```

---

## 2. 재구현: 설치 및 배포 설계

### 2.1 배포 대상 컴포넌트

```
┌─────────────────────────────────────────────────────────┐
│                   배포 아키텍처                           │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  A. 서버 (Settings API + Admin Dashboard)               │
│     └─ Docker / Cloud 배포                               │
│                                                          │
│  B. 클라이언트 SDK (npm 패키지)                           │
│     └─ npm install @org/managed-settings-sdk             │
│                                                          │
│  C. CLI 플러그인 (Claude/Codex 통합)                     │
│     └─ 기존 도구의 managed-settings.json 또는 플러그인    │
│                                                          │
│  D. 관리 에이전트 (선택적 — 데몬)                         │
│     └─ 설정 동기화 + 파일 감시 전용 백그라운드 프로세스     │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 2.2 서버 배포

```yaml
# docker-compose.yml
services:
  api:
    image: managed-settings-api:latest
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://...
      JWT_SECRET: ${JWT_SECRET}
      ADMIN_API_KEY: ${ADMIN_API_KEY}
    depends_on:
      - db

  dashboard:
    image: managed-settings-dashboard:latest
    ports:
      - "8080:80"
    environment:
      API_URL: http://api:3000

  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: managed_settings
```

### 2.3 클라이언트 SDK 설치

```bash
# npm 패키지로 배포
npm install @org/managed-settings-sdk

# 또는 Claude Code 플러그인으로
claude plugin install @org/managed-settings-plugin
```

### 2.4 클라이언트 초기 설정 (Onboarding)

Claude Code의 온보딩 패턴을 차용:

```
최초 실행 시:
│
├─ 1. 서버 URL 입력 (또는 환경변수)
│     MANAGED_SETTINGS_SERVER=https://settings.company.com
│
├─ 2. 인증
│     ├─ API 키 방식: MANAGED_SETTINGS_API_KEY=msk-...
│     └─ OAuth 방식: 브라우저 열기 → 콜백 → 토큰 저장
│
├─ 3. 조직 선택 (멀티 조직 시)
│     "You belong to 2 organizations. Select one:"
│     > Acme Corp (acme-123)
│       Beta Inc (beta-456)
│
├─ 4. 초기 설정 동기화
│     ├─ Remote settings fetch
│     ├─ Policy limits fetch
│     └─ 캐시 파일 생성
│
└─ 5. 완료
      "✓ Connected to Acme Corp. Settings synced."
      "  Next sync in 60 minutes (or run 'msctl sync' manually)"
```

### 2.5 설정 파일 구조 (클라이언트)

```
~/.managed-settings/
├── config.json              # 클라이언트 설정 (서버 URL, 인증)
├── remote-settings.json     # 원격 설정 캐시
├── policy-limits.json       # 정책 캐시
├── audit.log                # 로컬 감사 로그
└── credentials/
    └── token.json           # OAuth 토큰 (mode 0o600)
```

```typescript
// config.json
{
  "serverUrl": "https://settings.company.com",
  "orgId": "acme-123",
  "authMethod": "oauth",  // 'apikey' | 'oauth'
  "pollingIntervalMs": 3600000,  // 1시간
  "autoUpdatesChannel": "stable",
  "installMethod": "npm"
}
```

---

## 3. 통합 방식 설계

### 3.1 Claude Code 통합

```
방법 A: managed-settings.json 직접 생성 (가장 단순)
────────────────────────────────────────────────
관리 에이전트가 /etc/claude-code/managed-settings.json을 주기적으로 갱신
→ Claude Code의 기존 changeDetector가 자동 감지 + 적용
→ 코드 수정 불필요

방법 B: 환경변수 주입
────────────────────────────────────────────────
.bashrc 또는 .zshrc에 환경변수 설정
→ Claude Code 시작 시 자동 적용

방법 C: Claude Code 플러그인
────────────────────────────────────────────────
플러그인 마켓플레이스에 등록
→ claude plugin install managed-settings
→ 가장 깔끔하지만 플러그인 API 의존
```

### 3.2 Codex / 기타 도구 통합

```
방법 A: 범용 CLI 래퍼
────────────────────────────────────────────────
msctl wrap codex -- "your prompt"
→ 설정 로드 → 환경변수 주입 → codex 실행

방법 B: dotenv 스타일
────────────────────────────────────────────────
msctl env > /tmp/managed.env
source /tmp/managed.env && codex "your prompt"

방법 C: SDK 직접 통합
────────────────────────────────────────────────
import { ManagedSettingsClient } from '@org/managed-settings-sdk'
const client = new ManagedSettingsClient({ serverUrl, orgId })
await client.load()
const env = client.getSettings().env
// Codex SDK에 주입
```

### 3.3 관리 에이전트 (데몬 모드)

```
msctl daemon start
│
├─ 백그라운드 프로세스 시작
├─ 60분 간격 설정 동기화
├─ /etc/claude-code/managed-settings.json 갱신
├─ 파일 변경 시 Claude Code 자동 감지
│
├─ 수동 동기화: msctl sync
├─ 상태 확인:   msctl status
└─ 중지:        msctl daemon stop
```

```
systemd 서비스 (Linux):
─────────────────────
[Unit]
Description=Managed Settings Sync Agent
After=network.target

[Service]
ExecStart=/usr/local/bin/msctl daemon start --foreground
Restart=always
RestartSec=30
User=root  # managed-settings.json은 /etc/ 아래

[Install]
WantedBy=multi-user.target
```

---

## 4. 업데이트 전략

### 4.1 설정 업데이트 (자동)

```
관리자가 설정 변경 (Admin Dashboard)
         │
         ▼
  서버 DB 업데이트 (새 버전 + 체크섬)
         │
         ▼ (클라이언트 폴링 시)
  클라이언트 fetch → ETag 불일치 → 200 + 새 설정
         │
         ├─ 위험 설정 변경? → 보안 검사
         ├─ 캐시 업데이트 (메모리 + 파일)
         └─ managed-settings.json 갱신
                │
                └─ Claude Code changeDetector 감지 → 자동 적용
```

### 4.2 SDK/에이전트 업데이트 (수동 + 강제)

```
클라이언트 시작 시
  │
  ├─ 서버에 최소 버전 확인
  │   GET /api/client/minimum-version
  │   Response: { minimumVersion: "2.0.0", updateUrl: "..." }
  │
  ├─ 현재 버전 < minimumVersion?
  │   ├─ YES → "Update required. Run: npm update @org/managed-settings-sdk"
  │   │        → 강제 종료 (선택적)
  │   └─ NO → 정상 진행
  │
  └─ 권장 버전 확인 (선택적)
      └─ "New version available: 2.1.0. Run 'msctl update' to upgrade."
```

---

## 5. 오프라인/에어갭 환경 지원

```
온라인 머신에서:
  msctl export --org acme-123 --output settings-bundle.tar.gz
  # 설정 + 정책 + 체크섬 패키징

오프라인 머신에서:
  msctl import settings-bundle.tar.gz
  # → ~/.managed-settings/remote-settings.json 생성
  # → /etc/claude-code/managed-settings.json 생성
```

---

> **다음 문서**: [Part 6 - 인터페이스 및 관리자 화면 설계](./06-interface-admin-dashboard.md)
