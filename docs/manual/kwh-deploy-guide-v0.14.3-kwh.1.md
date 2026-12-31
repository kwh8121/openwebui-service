# Production Deployment Guide — `v0.14.3-kwh.1`

이 문서는 `v0.14.3-kwh.1`의 릴리스별 실행·판정 기준이다. 정상 배포 경로는
[`Deploy approved production release`](../../.github/workflows/deploy-approved-production-release.yaml) workflow다.
수동 fallback의 공통 명령은 [v0.11.3 가이드](./kwh-deploy-guide-v0.11.3-kwh.1.md)를 참조하되,
태그·digest·판정 기준은 이 문서를 적용한다. 운영 상태는 dispatch 직전에 다시 조회한다.

권위 순서: [협업 규약 Protocol v1.2.1](./github-control-plane-local-agent-handoff.ko.md) →
[CI/CD 메커니즘](./github-actions-ghcr-release-deployment.md) →
[릴리스 루틴](./kwh-release-routine.md) → 이 가이드.

> **이번 릴리스의 핵심 위험**
>
> 1. **모든 브라우저 사용자가 다시 로그인해야 한다.** 배포 전에 공지한다.
> 2. 첫 기동 때 API 키를 해시로 바꾼다. **마이그레이션이 시작된 뒤에는 이미지 롤백만으로 되돌릴 수 없고 §4 백업 복원이 필요하다.**
> 3. `auth.active`가 참이 아닌 계정은 보관 처리돼 로그인할 수 없다. §3.6에서 대상 수를 먼저 확인한다.

## 1. Release identifiers

| 항목                              | 값                                                                                                         |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Version                           | `v0.14.3-kwh.1`                                                                                            |
| Main tip SHA / annotated tag 대상 | `d0ad9f4e4b81a06f3688343cf2a09338a540c392` (PR #87 merge commit)                                           |
| GHCR 배포 이미지                  | `ghcr.io/kwh8121/openwebui-service:v0.14.3-kwh.1`                                                          |
| OCI index digest                  | `sha256:9b3d1f2553292603539954ca89d20dbdd120f1b0e89846ed579baf56c00d02b7`                                  |
| linux/amd64 manifest digest       | `sha256:5399f483451a5883283df74741f19cfcedf81084ae4b1ea016872f8072828d46`                                  |
| Git-SHA parity tag                | `ghcr.io/kwh8121/openwebui-service:git-d0ad9f4` (dispatch 전 digest 일치 재확인)                           |
| GH Actions build                  | `https://github.com/kwh8121/openwebui-service/actions/runs/52918531559` (success, head SHA 일치)           |
| RC                                | `v0.14.3-kwh.1-rc.1`(`a82ddd3ff`) 게이트 PASS. 배포 대상 아님                                              |
| Base upstream                     | Open WebUI `v0.14.3` (`dd63cdd5e`)                                                                         |
| Fork carryovers                   | Koreatimes 브랜드, `WEBUI_NAME` 접미사 제거, 추천 프롬프트 기본값, fork workflow, middleware guard, KOR-71 |
| Rollback 후보                     | `v0.13.5-kwh.1` per Issue #85 (+ §4 백업 복원). §3에서 실제 운영 태그·digest를 재조회해 확정               |

프로덕션에서도 dispatch 전에 `RepoDigests`를 확인한다. `main`, `latest`, RC 태그는 배포 대상이 아니다.

## 2. Deployment overview

배포 대상은 upstream `v0.14.0`~`v0.14.3`을 fork에 통합한 이미지다. 네 버전 모두 보안 수정을 포함한다.
변경 상세와 마이그레이션 전체 표는 [v0.14.3 변경 참고](../references/openwebui-v0.14.3-release-notes.md)를 따른다.

- **로그인**: 토큰을 HTTP-only 쿠키로 옮기고, HTTPS 접속이면 세션을 브라우저 키에 묶는다.
  reverse proxy가 `X-Forwarded-Proto: https`를 전달해야 HTTPS로 인식한다.
- **데이터**: 신규 Alembic revision 15개. 시작 `5e7a2c9d4b13`, 종료 `a8c3e5f2d917`.
  v0.13.5처럼 채팅 전체를 옮기는 변환은 없다.
- **도구·Function**: 메서드가 `async def`여야 한다. 로드할 때 자동 변환하며, 실패하면 로그에 메서드 이름이 나온다.
- **새 기능**: 팀, 폴더 작업, 캔버스, 아티팩트, Home 위젯, 노트 이력이 추가된다. 캔버스와 아티팩트는 기본으로 켜진다.

배포 시 Pipelines 이미지와 OAuth env 구조는 변경하지 않고 `openwebui`만 교체한다.

## 3. Prerequisites verification

workflow의 `Validate deploy environment`와 [v0.11.3 가이드 §3](./kwh-deploy-guide-v0.11.3-kwh.1.md)을 적용한다.
프로덕션 에이전트는 dispatch 전에 다음을 Issue에 기록한다. DB는 읽기 전용으로 열고 건수만 적는다.

1. 현재 컨테이너의 실행 상태, immutable 이미지 태그·digest. 예상값은 `v0.13.5-kwh.1`이며,
   실제 관측값을 롤백 기준으로 삼는다. 다르면 중단해 재평가한다.
2. 실행 중 컨테이너의 `alembic current`가 `5e7a2c9d4b13`인지. 다르면 중단해 migration 기대를 다시 계산한다.
3. 최종 태그와 `git-d0ad9f4`의 OCI index digest가 §1과 같은지.
4. compose project `openwebui`, GHCR 인증, `.env.openwebui.oauth`, 데이터 bind mount,
   `/app/pipelines`와 백업 대상의 존재·읽기 권한. 디스크 여유는 직전 백업(2.9G)과 새 이미지를 함께 담을 수 있어야 한다.
5. `ENABLE_DB_MIGRATIONS`가 미설정 또는 기본 `True`인지. `false`이면 배포 중단.
6. **보관될 계정 수**: `SELECT active, COUNT(*) FROM auth GROUP BY active;`
   `1`이 아닌 행이 있으면 배포를 멈추고 관리자에게 알린다. 관리자가 의도한 비활성 계정인지 확인한 뒤 진행한다.
7. **역할이 빈 메시지 수**: `SELECT COUNT(*), COUNT(DISTINCT chat_id) FROM chat_message WHERE role = '' OR role IS NULL;`
   0이 아니면 해당 채팅은 이어 쓸 때 `'role'` 오류가 날 수 있다([upstream #36889](https://github.com/open-webui/open-webui/issues/36889)).
   현재 운영 버전에도 있는 문제이므로 배포를 막지는 않는다. 건수를 기록하고 수정 릴리스가 필요한지 관리자가 정한다.
8. 사용자·채팅·`chat_message`·Tool·Function·API 키·자동화·노트·Knowledge·채널 개수.
9. HTTPS를 처리하는 reverse proxy가 `X-Forwarded-Proto`를 전달하는지. 확인할 수 없으면 `UNKNOWN`으로 적고 §7.1에서 판정한다.
10. 로그인 토큰을 복사해 쓰는 스크립트, 내장 도구 이름을 적어 둔 프롬프트, webhook 이벤트 이름에 의존하는 연동이 있는지.
11. 실행 중인 Open WebUI가 **한 개**인지(worker·replica 포함). upstream은 구·신 버전 혼재를 금지한다.
12. **재로그인 공지**가 사용자에게 전달됐는지. 관리자가 확인한다.

OAuth credential, API key, cookie, DB 내용은 출력하지 않는다. PersistentConfig 실효값은 env와
다를 수 있으므로 관리자 설정에서 확인한다.

**Pipelines 분기:** dispatch 직전 컨테이너와 `http://127.0.0.1:9099/openapi.json`을 확인한다.
실행 중이고 API가 200이면 `check_pipelines=true`, §7.4·§9에서 PASS/FAIL을 기록한다.
의도적으로 중지한 상태면 사유를 적고 `check_pipelines=false`로 dispatch하며 §7.4·§9를 **SKIPPED**로 기록한다.
SKIPPED는 통과가 아니다. 배포 과정에서 Pipelines를 새로 기동하거나 재생성하지 않는다.

## 4. Pre-deployment backup — MANDATORY

이번 릴리스는 API 키를 **비가역으로 변환**하므로 백업 없이는 진행하지 않는다.
workflow는 이미지 pull 뒤 `openwebui`를 정지하고 SQLite WAL이 닫힌 상태에서 데이터와
`/app/pipelines`를 tar로 백업한다. env 파일은 owner-only 사본으로 따로 보존한다.
백업 경로·크기·mode와 `tar -tzf` 검사 결과를 Issue에 기록한다. 실패하면 새 이미지를 기동하지 않는다.
배포가 종료·승인될 때까지 이 백업을 삭제하거나 덮어쓰지 않는다.

`v0.13.5-kwh.1` 배포 때 만든 백업(`v0.13.3` 데이터)은 이번 배포의 복원 대상이 **아니다.**

## 5. Deployment execution

배포 요청 Issue와 GitHub `production` Environment가 승인된 뒤 프로덕션 에이전트가 workflow를 dispatch한다.

| 입력                     | 값                                                   |
| ------------------------ | ---------------------------------------------------- |
| `tag`                    | `v0.14.3-kwh.1`                                      |
| `issue_number`           | 이 릴리스의 Production deployment request Issue 번호 |
| `guide_commit`           | Issue가 참조한 이 가이드 포함 `main` 전체 SHA        |
| `check_pipelines`        | §3의 실제 관측 결과에 따른 `true` 또는 `false`       |
| `health_timeout_seconds` | **`900`**                                            |

직전 배포는 채팅 907개를 변환하면서도 `/health`까지 2분 21초였다. 이번에는 그런 변환이 없지만 의존성이 바뀌어
첫 기동의 도구 설치가 길어질 수 있으므로 기본값 300보다 여유를 둔다.

수동 fallback이 필요한 경우에만 [v0.11.3 가이드 §5.2](./kwh-deploy-guide-v0.11.3-kwh.1.md)의
순서를 적용한다. `OPENWEBUI_IMAGE_TAG=v0.14.3-kwh.1`이며 다른 서비스는 교체하지 않는다.

## 6. Migration monitoring

예상 `Running upgrade`는 **15건**이다. 첫 건은 `5e7a2c9d4b13 -> c4e1a7f9b2d3`, 마지막은 `7d2f4b9c1e60 -> a8c3e5f2d917`이다.
이후 `Application startup complete`, `/health` 200, `/_app/version.json` = §1 SHA,
`alembic current = a8c3e5f2d917`을 확인한다.
다른 revision, `Can't locate revision`, `Generating new WEBUI_SECRET_KEY`, `Traceback`, `sqlalchemy.exc`,
`IntegrityError`, `OperationalError`, `ModuleNotFoundError`가 나오면 중단하고 §8을 따른다.

`Methods must be defined with async def`는 해당 도구만 쓰지 못한다는 뜻이다. 배포를 되돌리지 말고 도구 ID와 메서드 이름을 기록한다.

**`/health` 시간 초과 시**: workflow는 실패로 끝나지만 컨테이너는 정지하지 않는다. **재시작하지 않는다.**
로그와 CPU·메모리·디스크 I/O를 확인해 Issue에 기록하고 관리자 판단을 기다린다.

## 7. Post-deployment smoke checklist

아래 브라우저 검수는 요청 시점에 **pending**이다. 기술 배포 PASS와 관리자 acceptance를 구분한다.

### 7.1 Authentication

- [ ] 기존 브라우저가 로그인 화면으로 이동하고, Google OAuth로 다시 로그인됨
- [ ] 새로고침, 새 탭, 20분 이상 경과 뒤에도 로그인이 유지됨(access token 기본 15분 갱신)
- [ ] 로그인 쿠키에 `HttpOnly`와 `Secure`가 있음(브라우저 개발자 도구). `Secure`가 없으면 proxy의 `X-Forwarded-Proto`를 확인
- [ ] 로그아웃하면 다른 탭도 로그아웃됨

### 7.2 Data integrity

- [ ] `alembic current = a8c3e5f2d917`, SQLite integrity check = `ok`
- [ ] 사용자·채팅·`chat_message`·API 키·노트·Knowledge 개수가 §3.8과 같음(배포 뒤 새로 생긴 행은 구분)
- [ ] 보관된 계정 수(`user.archived_at IS NOT NULL`)가 §3.6에서 승인한 수와 같음
- [ ] `api_key.key`가 `sk-`로 시작하는 행이 0개
- [ ] 오래된 채팅과 긴 채팅을 열고 이어서 답할 수 있음

### 7.3 Fork carryovers

- [ ] 로고·스플래시·favicon·manifest와 인스턴스명 `Koreatimes`, `(Open WebUI)` 접미사 없음
- [ ] 추천 프롬프트 카드는 입력란만 채우고 자동 전송하지 않음
- [ ] UI 버전 `v0.14.3`, `/_app/version.json` = §1 SHA
- [ ] KOR-71: 코드 인터프리터(Pyodide)로 `/mnt/uploads`에 만든 SVG 대신 안내 문구가 보임

### 7.4 Functional smoke

- [ ] 기본 모델 대화·제목 생성, 응답 스트리밍
- [ ] 작은 문서 업로드 후 RAG 응답과 인용
- [ ] Workspace Model/Tool/Function/Skill/Knowledge/Prompt 목록, 기존 채널 메시지
- [ ] 기존 도구·Function·Pipe를 한 번씩 실행(`async` 변환 확인)
- [ ] API 키를 쓰는 기존 연동이 있으면 호출 1회
- [ ] Pipelines: §3에서 `true`면 PASS/FAIL, `false`면 SKIPPED와 사유

### 7.5 Version-specific spot check

- [ ] 새 메뉴(팀, Tasks, 캔버스, 아티팩트, Home)의 노출 범위가 의도와 맞는지. 필요하면 관리자 설정에서 권한을 끈다.
- [ ] Machine을 쓰는 경우 연결 상태와 "Open WebUI Access" 설정(기본 꺼짐)
- [ ] 자동화를 쓰는 경우 일정과 다음 실행 시각
- [ ] `.doc`·`.ppt`를 올리는 사용자가 있으면 `.docx`·`.pptx`로 저장하도록 안내

구성되지 않은 기능은 SKIPPED, 관찰하지 못한 항목은 UNVERIFIED로 남긴다.

## 8. Rollback procedure

인증 장애, 데이터 손실, 건강 상태 불량, 핵심 스모크 실패 시 변경을 멈추고 Issue에 기록한다.
workflow는 새 컨테이너 기동 **전** 실패만 이전 서비스를 자동 복구한다. 기동 후에는 데이터를
보존하고 관리자 판단을 기다린다.

### 8.1 이미지 롤백 — 새 컨테이너가 DB를 건드리기 전까지만

로그에 `Running upgrade`가 한 줄도 없다는 증거가 있을 때만 §3의 실제 이전 태그·digest로 이미지 롤백을 검토한다.
**`Running upgrade`가 하나라도 실행됐다면 이 경로를 쓰지 않는다.** 이전 버전은 새 스키마와 해시된 API 키를 읽지 못한다.

### 8.2 Full 롤백 — 마이그레이션 시작 후 유일한 복구 경로

관리자 명시 승인 후 검증된 §4 백업으로 복구한다.

1. 컨테이너를 정지하고 실패 상태의 DB·로그·업로드·pipelines를 별도 위치에 보존한다.
2. §4 아카이브로 `openwebui/` 데이터와 `/app/pipelines`를 복원한다.
3. `.env.openwebui.oauth`를 owner-only 사본과 대조하되 내용을 출력하지 않는다.
4. §3의 실제 이전 태그로 `OPENWEBUI_IMAGE_TAG`를 설정하고 `up -d --no-deps openwebui`를 실행한다.
5. `/health`, `alembic current = 5e7a2c9d4b13`, SQLite integrity, §3.8의 데이터 개수를 확인한다.

백업 시점 이후 데이터는 사라진다. 사용자는 다시 로그인해야 할 수 있다.

### 8.3 Failed-upgrade 디렉터리 보존

실패한 새 이미지의 데이터와 로그를 보존하고 기존 백업을 덮어쓰지 않는다. 같은 immutable 태그를
재빌드하지 않는다. 수정 릴리스는 새 `-kwh.2` 태그를 쓴다.

## 9. Success markers to record

프로덕션 에이전트는 Issue에 다음을 기록한다.

- 시작·종료 UTC, 이전 이미지 태그·digest·상태, 새 이미지 digest
- 백업 경로·크기·권한·`tar -tzf` 검사
- §3.6 보관 대상 계정 수, §3.7 역할이 빈 메시지 수
- `Running upgrade` 15건과 최종 revision, `/health` 200 도달 시각, version SHA, 브랜드
- §3.8 대비 §7.2 개수, 도구·Function 로드 오류
- §7 항목별 PASS/FAIL/SKIPPED/UNVERIFIED, Pipelines 분기, workflow URL

관리자 브라우저 acceptance는 별도 코멘트까지 pending이다.

개발 측 증적:

- RC `v0.14.3-kwh.1-rc.1`(`a82ddd3ff`) 축적 데이터 게이트 **PASS**: upgrade 15건, `alembic current == heads`(`a8c3e5f2d917`), SQLite integrity `ok`, `/health` 144초, Pipelines API 200, 데이터 개수 변화 없음. 최종 태그의 코드 트리는 RC와 같다.
- 가상 데이터 변환 13개 항목 PASS. 변환된 DB에서 기존 API 키 동작, 보관 계정 로그인 거부, 쿠키 `HttpOnly`, `X-Forwarded-Proto: https`일 때 `Secure`를 확인했다.
- RC 이미지 안의 백엔드 pytest 11건 PASS. PR #87 CI는 필수 fork 가드를 포함해 모두 PASS.
- 최종 태그 로컬 게이트는 이 문서를 커밋할 때 실행 전이다. **결과는 배포 요청 Issue에 기록하며, PASS가 없으면 dispatch하지 않는다.**
- 로컬 미검증: Google OAuth, 실제 HTTPS 세션 갱신, 모델 대화, RAG, 팀·캔버스·아티팩트 화면, 운영 규모의 마이그레이션 시간.

## Appendix A. Environment variable reference

| 변수                                                                         | 값 또는 판정                                                             |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `OPENWEBUI_IMAGE_TAG`                                                        | 배포 `v0.14.3-kwh.1`; 롤백은 §3의 실제 이전 태그 + §8.2 복원             |
| `OPENWEBUI_LOCAL_DATA`                                                       | `/home/ubuntu/openwebui/openwebui` (운영에서 재확인)                     |
| `OPENWEBUI_DEPLOY_ENV_FILE`                                                  | `/home/ubuntu/openwebui/.env.openwebui.oauth` (운영에서 재확인)          |
| `PIPELINES_LOCAL_DATA`                                                       | `/app/pipelines` (운영에서 재확인)                                       |
| `WEBUI_NAME`                                                                 | `Koreatimes` 예상; PersistentConfig 실효값 확인                          |
| `ENABLE_OAUTH_SIGNUP`, `ENABLE_OAUTH_PERSISTENT_CONFIG`, `ENABLE_LOGIN_FORM` | 운영 env와 실효값 확인; 비밀값 출력 금지                                 |
| `ENABLE_DB_MIGRATIONS`                                                       | 미설정/기본 `True` 필요; `false`이면 중단                                |
| `ENABLE_BROWSER_SESSION_BINDING`                                             | v0.14.2 신규, 기본 `True`. 이번 배포에서 바꾸지 않음                     |
| `JWT_EXPIRES_IN`                                                             | `-1`이나 `0`이면 무기한이 아니라 `SESSION_MAX_AGE`(90일)로 바뀜          |
| `FORWARDED_ALLOW_IPS`                                                        | 미설정이면 `*`. 제한했다면 reverse proxy 주소를 포함해야 함              |
| `CORS_ALLOW_ORIGIN`                                                          | `*`이면 기동 로그에 보안 경고가 나옴. 별도 후속 과제로 기록              |
| `RAG_*`, `TASK_MODEL*`                                                       | 새 이름이 생겼지만 기존 이름도 동작. 이번 배포에서 바꾸지 않음           |
| `ENABLE_ORJSON`                                                              | 더 이상 쓰지 않음. `false`로 두었다면 `ENABLE_JITER=false`로 옮길지 검토 |

compose project는 `openwebui`로 명시한다. OAuth credential과 API key를 문서·Issue에 적지 않는다.

## Appendix B. External references

1. [협업 규약 Protocol v1.2.1](./github-control-plane-local-agent-handoff.ko.md)
2. [CI/CD 메커니즘](./github-actions-ghcr-release-deployment.md)
3. [릴리스 루틴](./kwh-release-routine.md)
4. [이전 릴리스 가이드](./kwh-deploy-guide-v0.13.5-kwh.1.md)
5. [upstream v0.14.3 변경 참고](../references/openwebui-v0.14.3-release-notes.md)
6. Issue #85 — 마지막 완료된 production 배포 증적
