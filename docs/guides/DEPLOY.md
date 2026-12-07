# 클라우드 배포 런북 (오라클 VM)

폰(텔레그램)·데스크톱 설치본이 붙는 클라우드 Core(`pa-core` + cloud-bot 게이트웨이)를
오라클 Always Free VM에 올린다. 2026-12 Fly.io에서 이전(D-028, D-017 대체).
이 문서의 명령은 **오너가 본인 머신/계정에서** 실행한다(비밀값·SSH 키 필요).

> 격리 모델은 D-013 참조. v0는 단일 오너(user_id=1), Google 연결은 플랫폼 전역(단일 계정).

## 구성

| | |
|---|---|
| VM | 오라클 도쿄, `VM.Standard.E2.1.Micro`(AMD, 1GB) + 스왑 2GB, Ubuntu 24.04 |
| 주소 | `161.33.194.73` → `https://161-33-194-73.sslip.io` (sslip.io = IP를 담은 무료 DNS) |
| 서버 디렉터리 | `/opt/miya` — `docker-compose.yml`·`Caddyfile`(CI가 복사), `.env`(비밀값), `data/`(SQLite) |
| 컨테이너 | `app`(이미지 `miya-app:latest`, :8080) + `caddy`(80/443, Let's Encrypt 자동 발급) |
| 배포 | `main` 푸시 → `.github/workflows/deploy.yml`이 러너에서 빌드 → `docker save \| ssh docker load` |

**서버에서 빌드하지 않는다** — 1GB에서 Rust 릴리스 빌드는 메모리가 모자란다. 레지스트리(GHCR)도
쓰지 않아 서버 쪽 로그인 설정이 없다.

⚠️ **IP가 바뀌면**(VM 재생성 등) 세 곳을 같이 바꾼다: `deploy/Caddyfile`,
`apps/main/src/config/cloud.config.ts`(→ 설치본 재릴리스), `deploy.yml`의 `DEPLOY_HOST`·
`DEPLOY_KNOWN_HOST`(`ssh-keyscan -t ed25519 <IP>`).

## 0. 사전 준비
- 오너 SSH 키: `~/.ssh/miya.key` (VM 생성 시 받은 키. **저장소 안에 두지 말 것** — 공개 저장소).
  `ssh -i ~/.ssh/miya.key ubuntu@161.33.194.73`
- 오라클 Security List에 TCP 80·443 인바운드, VM iptables에도 허용(초기 세팅 때 완료, `netfilter-persistent`로 영속).
- (선택) 텔레그램 [@BotFather] **봇 토큰**과 본인 **chat id**(@userinfobot, 또는 봇에 메시지 후
  `https://api.telegram.org/bot<TOKEN>/getUpdates`의 `chat.id`). **`TELEGRAM_BOT_TOKEN`을 비우면
  텔레그램 없이 게이트웨이(데스크톱)만 뜬다** — 2026-12 현재 이 상태로 운영.

## 1. 데스크톱에서 Google 연결 (이미 했으면 생략)
앱에서 Google 연결(OAuth) 1회 수행. 동의화면은 이미 Production(2026-06-10).
→ 장수명 refresh token이 OS 키체인에 저장됨.

## 2. 서버 .env 만들기
양식은 `deploy/.env.example`. 비밀값이 채팅·셸 기록에 남지 않게 **파이프로 바로** 넣는다.

```powershell
# (1) 키체인의 Core 비밀값(PA_SECRET_*)을 서버로 바로 이식 — 화면에 출력하지 않는다
core\target\release\pa-core.exe --data-dir . --export-secrets | ssh -i ~/.ssh/miya.key ubuntu@161.33.194.73 "cat >> /opt/miya/.env && chmod 600 /opt/miya/.env"
```
(access token은 1시간짜리라 이식 안 함 — 클라우드가 refresh로 재발급.)

```bash
# (2) 서버에 접속해 나머지를 채운다
ssh -i ~/.ssh/miya.key ubuntu@161.33.194.73
echo "PA_SESSION_SECRET=$(openssl rand -base64 32)" >> /opt/miya/.env
nano /opt/miya/.env   # OWNER_EMAIL, GOOGLE_LOGIN_CLIENT_ID, (선택) TELEGRAM_* 입력
```
`GOOGLE_LOGIN_CLIENT_ID`는 `cloud.config.ts`의 `BAKED.googleLoginClientId`와 같은 값.

## 3. 배포
- 자동: `main` 푸시(문서만 바뀐 푸시는 스킵). 수동: Actions 탭 → Deploy to Oracle VM → Run workflow.
- CI 인증: 저장소 secret **`ORACLE_SSH_KEY`**(배포 전용 키 `~/.ssh/miya-deploy`의 개인키 전체).
  공개키는 서버 `~/.ssh/authorized_keys`에 등록돼 있다. 호스트 키는 workflow에 고정.
- 로컬에서 직접(긴급 시, Docker Desktop 필요):
  ```bash
  docker build -t miya-app:latest .
  scp -i ~/.ssh/miya.key deploy/docker-compose.yml deploy/Caddyfile ubuntu@161.33.194.73:/opt/miya/
  docker save miya-app:latest | gzip | ssh -i ~/.ssh/miya.key ubuntu@161.33.194.73 "gunzip | docker load"
  ssh -i ~/.ssh/miya.key ubuntu@161.33.194.73 "cd /opt/miya && docker compose up -d"
  ```

## 4. 검증
- `curl https://161-33-194-73.sslip.io/` → `ok`(게이트웨이 헬스).
- `ssh … "cd /opt/miya && docker compose logs -f app"` → `pa-core starting`, `db ready`,
  `core.ready`, `[gateway] WS listening on :8080`, (텔레그램 켰을 때) `long-polling 시작`, `게이트웨이 인증: Google 로그인(세션 JWT)`.
- 폰에서 봇에게 DM("오늘 일정 알려줘") → 응답. 일정 추가 → 인라인 예/아니요 → 생성.
- 설치본 실행 → "Google로 로그인" → 접속.
- `docker compose restart app` 후에도 `data/pa.sqlite` 유지 확인.

## 5. 트러블슈팅
- **invalid_grant**: refresh token 만료/취소. 데스크톱에서 재그랜트 → 2단계 재이식(.env의 기존 줄은 지우고).
- **401 Unauthorized(telegram)**: 봇 토큰 오타 → .env 수정 후 `docker compose up -d`.
- **403 / scope 부족**: Google 동의 스코프(`calendar.events`) 확인. (project_google_oauth_production 참고)
- 봇이 "허가된 사용자만" 응답: `TELEGRAM_ALLOWED_CHAT_IDS`에 본인 chat id 포함 여부 확인.
- 인증서 발급 실패: 80 포트가 밖에서 열려 있는지(Security List + iptables) 확인 — `docker compose logs caddy`.
- 비용 한도 초과 메시지: 설정의 일일 cap(기본 $1) 조정.

## 7. 백업 / 복구
- **자동 백업**: `/etc/cron.d/miya-backup`이 매일 04:00 KST에 `sqlite3 .backup`(실행 중에도 안전)으로
  `/opt/miya/backups/pa-YYYY-MM-DD.sqlite`를 만들고 14일 지난 건 지운다. 호스트에 `sqlite3` 필요.
  VM을 새로 만들면 다시 깔 것:
  ```bash
  sudo apt-get install -y sqlite3
  echo '0 19 * * * root sqlite3 /opt/miya/data/pa.sqlite ".backup /opt/miya/backups/pa-$(date +\%F).sqlite" && find /opt/miya/backups -maxdepth 1 -name "pa-*.sqlite" -mtime +14 -delete' | sudo tee /etc/cron.d/miya-backup
  ```
- ⚠️ 백업이 **같은 VM 안**에 있다 — VM·계정이 사라지면(Fly 때처럼) 같이 사라진다. 가끔 PC로 내려받는다:
  `scp -i ~/.ssh/miya.key ubuntu@161.33.194.73:/opt/miya/backups/pa-<날짜>.sqlite .`
- **복구**: `docker compose stop app` → 기존 `data/pa.sqlite*`를 옮겨 두고 → 단일 파일(WAL 없이)을
  `data/pa.sqlite`로(root 소유) → `docker compose start app`. 옛 스키마여도 Core가 시작 시 마이그레이션한다.
  로컬 DB를 올릴 땐 WAL까지 합친 스냅샷을 만든다(Python `sqlite3`의 `backup()` 등).

## 6. 데스크톱 접속 방식
- **설치본**: 기본 remote. `cloud.config.ts`의 주소로 붙고 첫 실행 시 Google 로그인(9절).
- **dev**: 기본 local(로컬 Core). 클라우드로 붙어 보려면 `$env:PA_CORE_MODE="remote"; npm run dev`.
- remote 모드에선 로컬 Core를 띄우지 않는다 → 단일 라이터(이중 쓰기/알림 방지). 끊기면 자동 재연결.
- 토큰 방식(`PA_GATEWAY_TOKEN`)은 전환기 병행용 — 필요하면 .env에 `PA_GATEWAY_TOKEN=$(openssl rand -hex 32)`.

## 9. Google 로그인 빌드 (범위 A)
데스크톱 앱이 Google 로그인 → 클라우드가 세션 JWT 발급 → 게이트웨이 접속. 오너 1명(이메일
화이트리스트)용. 설계: D-014.

### 9-1. Google "Desktop app" OAuth 클라이언트
- Google Cloud Console → 사용자 인증 정보 → OAuth 클라이언트 ID → **데스크톱 앱** → client id 확보.
- ⚠️ 반드시 **"데스크톱 앱"** 타입. **"웹 애플리케이션"** 타입이면 토큰 교환에서 `client_secret is missing`(400).

### 9-2. 클라우드 설정
.env에 `OWNER_EMAIL`, `GOOGLE_LOGIN_CLIENT_ID`, `PA_SESSION_SECRET`(2단계). 반영: `docker compose up -d`.

### 9-3. 데스크톱 빌드에 client id / secret 넣기
- **client id**: `cloud.config.ts`의 `BAKED.googleLoginClientId`(비밀 아님, 커밋 가능).
- **client secret**: 소스엔 placeholder(`__PA_CLIENT_SECRET__`)만, 빌드 시 주입.
  - 로컬 패키징: `$env:PA_GOOGLE_LOGIN_CLIENT_SECRET="<secret>"` 후 `npm run package:win`.
  - CI: 저장소 secret `PA_GOOGLE_LOGIN_CLIENT_SECRET`(`release-desktop.yml`이 주입).

### 9-4. 실행/검증
- 오너 이메일이 아니면 403("허용된 사용자가 아닙니다"). 세션 만료 시 자동으로 로그인 화면 복귀.

> 범위 B(타인 가입·per-user Google·결제)는 `SAAS-LAUNCH-PLAN.md`. 이음새는 `auth.ts mintSession`,
> `gateway.ts`(user_id 주입), `core-rpc supervisor.request`.
