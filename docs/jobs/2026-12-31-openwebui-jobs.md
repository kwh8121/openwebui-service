# 2026-12-31 Open WebUI 작업일지

## 14:05 KST — `v0.13.5-kwh.1` 프로덕션 배포 관측 (개발 에이전트)

### 상태 인지

- [2026-11-26 작업일지](./2026-11-26-openwebui-jobs.md)의 재개 지점인 배포 [Issue #85](https://github.com/kwh8121/openwebui-service/issues/85)를 재조회했다. 세션을 시작했을 때 배포가 이미 진행 중이었다.
- 개발 세션은 GitHub를 읽기만 했다. dispatch, 승인, 운영 호스트 접속, Issue 코멘트 작성은 하지 않았다.

### 관측 결과

[run 52904126264](https://github.com/kwh8121/openwebui-service/actions/runs/52904126264) **성공**. `production` Environment 승인 기록이 있다.

| 단계                   | KST                 | 소요        |
| ---------------------- | ------------------- | ----------- |
| dispatch               | 13:50:11            | -           |
| 이미지 pull            | 13:51:11 ~ 13:53:46 | 2분 35초    |
| 서비스 정지와 백업     | 13:53:46 ~ 13:59:06 | 5분 20초    |
| 새 컨테이너 기동       | 13:59:08 ~ 13:59:10 | 2초         |
| `/health` 200 도달     | 13:59:10 ~ 14:01:31 | 2분 21초    |
| 서비스 중단(정지~정상) | 13:53:46 ~ 14:01:31 | 약 7분 45초 |

- 이전 이미지: `v0.13.3-kwh.1`(Issue #85의 예상과 일치).
- 새 이미지 digest: `sha256:b06d11747a37b6ddd114cdc214873a106db74aabbf7b22b63057d01a15720d1a`(배포 가이드 §1과 일치).
- 백업: `/home/ubuntu/prod-backup-preupgrade-20261231-045346-v0.13.3-kwh.1.tar.gz`(2.9G, mode 600). env 사본도 같은 이름의 `.env`로 있다.
- 입력: `health_timeout_seconds=1800`, Pipelines는 SKIPPED(의도된 중지).
- 기술 스모크 PASS: 컨테이너 running, `/health`·version·manifest 응답, 최근 로그 100줄에 오류 키워드 없음.

### DB 변환 판정

- 코드상 마이그레이션이 실패하면 예외가 다시 발생해 기동이 멈춘다(`backend/open_webui/config.py`의 `run_migrations`). 따라서 `ENABLE_DB_MIGRATIONS`가 꺼져 있지 않다면 `/health` 200은 변환이 끝까지 실행됐다는 뜻이다. 운영의 실제 설정값과 revision은 관측하지 않았다.
- **메시지 수 대조는 UNVERIFIED다.** 변환 코드(`5e7a2c9d4b13`)는 JSON으로 해석되지 않는 채팅을 로그 없이 건너뛰므로, 성공한 기동만으로 누락이 없다고 말할 수 없다.
- workflow 로그와 Issue #85에 `Running upgrade` 4건, 최종 revision, 변환 전후 채팅·메시지 수가 없다. 가이드 §3.6의 배포 전 기준값도 Issue에 없다.

### 다음 재개 지점

- 운영 에이전트: 가이드 §7.2와 §9 항목을 Issue #85에 기록한다.
  - `alembic current = 5e7a2c9d4b13`, SQLite integrity, `Running upgrade` 4건.
  - `chat` 수와 `chat_message` 행 수. 배포 전 기준값이 없으면 위 백업의 `webui.db`를 별도 위치에 풀어 구한다.
- 소유자: 가이드 §7의 브라우저 검수를 하고 Issue #85에 결과를 남긴다. 그 전까지 acceptance는 pending이다.
- 위 두 가지가 끝날 때까지 백업을 지우지 않는다. 변환 뒤에는 이미지 롤백이 불가하고 백업 복원만 가능하다.
- 미추적 Wire Desk 계획 문서 8개는 건드리지 않았다.

## 14:07 KST — Issue #85에 변환 대조 요청 코멘트 (개발 에이전트)

- 소유자 요청으로 [Issue #85 코멘트](https://github.com/kwh8121/openwebui-service/issues/85#issuecomment-8244896941)를 남겼다. 프로덕션 에이전트에게 가이드 §7.2·§9의 빠진 기록과 메시지 대조를 요청했다.
- 앞 섹션에는 `chat` 수와 `chat_message` 행 수를 비교한다고 적었으나, **메시지 ID 대조로 바꿨다.**
  - 서비스가 이미 열려 있어 새 메시지가 계속 추가된다.
  - 변환은 채팅에서 이미 삭제된 메시지의 옛 행도 지운다.
  - 백업의 `history.messages`에 있는 메시지는 현재 DB에 `<chat_id>-<message_id>` 행으로 있어야 한다.
- 다음 릴리스에 반영할 점: 데이터 변환이 있는 배포는 dispatch 전에 배포 전 수치가 Issue에 기록됐는지 확인한다.

## 14:08 KST — 브라우저 검수 결과 기록 (개발 에이전트)

- 소유자가 브라우저 검수에 문제가 없다고 보고했다. [Issue #85 acceptance 코멘트](https://github.com/kwh8121/openwebui-service/issues/85#issuecomment-8244926258)에 `PASS with follow-up`으로 옮겨 적었다. 항목별 관찰 내용은 받지 않아 개별 항목은 증적으로 쓰지 않았다.
- 남은 follow-up은 채팅 기록 변환 대조다. 프로덕션 에이전트의 기록을 기다린다.
- Issue #85는 열어 두었다. handoff 규약은 acceptance 뒤 Issue를 닫고 follow-up을 별도 Issue로 옮기도록 하므로, 닫을지는 소유자가 정한다.
- 대조가 끝날 때까지 배포 전 백업을 보존한다.

## 14:10 KST — 변환 대조 PASS, Issue #85 종료 (개발 에이전트)

- 소유자가 [Issue #85](https://github.com/kwh8121/openwebui-service/issues/85)를 14:09 KST에 닫았다. `v0.13.5-kwh.1` 배포는 완료됐고, 앞 섹션의 UNVERIFIED와 follow-up은 해소됐다.
- [대조 결과 코멘트](https://github.com/kwh8121/openwebui-service/issues/85#issuecomment-8244936816)의 기록(개발 세션이 직접 관측한 값은 아님):
  - revision `5e7a2c9d4b13`, SQLite integrity `ok`, `Running upgrade` 4건.
  - 백업의 채팅 907개와 메시지 9,786개를 ID로 대조해 누락 0건. JSON으로 해석되지 않는 채팅 0개.
  - 채팅 기록 변환은 14:00:09에 시작했고 마지막 진행 로그는 14:00:42였다(약 33초).
- 다음 릴리스 참고: 이 규모에서는 `/health`까지 2분 21초라 기본값 300초로도 충분했다. 데이터가 늘거나 변환이 더 무거우면 다시 판단한다.
- 배포 전 백업의 보존 조건(대조와 검수 완료)은 충족됐다. 삭제 여부와 시점은 소유자가 정한다.
- 미확인: Linear KOR-71에 배포 Issue가 링크됐는지(이 세션은 Linear 미인증).

## 15:55 KST — upstream v0.14.3 통합, 최종 태그 발행, 배포 요청 준비 (개발 에이전트)

### 결과

- upstream 최신은 `v0.14.3`(2026-12-18)이다. `v0.14.0`~`v0.14.3` 모두 보안 수정을 포함한다. 변경 요약은 [v0.14.3 변경 참고](../references/openwebui-v0.14.3-release-notes.md)에 있다.
- [PR #87](https://github.com/kwh8121/openwebui-service/pull/87)로 `main`에 병합했다(`d0ad9f4e4b81a06f3688343cf2a09338a540c392`). 최종 태그 `v0.14.3-kwh.1`을 이 커밋에 발행했다. 코드 트리는 검증한 RC(`a82ddd3ff`)와 같다.
- 최종 이미지 빌드 [run 52918531559](https://github.com/kwh8121/openwebui-service/actions/runs/52918531559) 성공. OCI index는 `sha256:9b3d1f2553292603539954ca89d20dbdd120f1b0e89846ed579baf56c00d02b7`이고 `git-d0ad9f4`와 같다. 릴리스 값과 판정 기준은 [배포 가이드](../manual/kwh-deploy-guide-v0.14.3-kwh.1.md)에 있다.
- **배포 요청 Issue는 아직 제출하지 않았다.** 최종 태그의 로컬 게이트를 실행하지 않았기 때문이다.

### 통합

- 충돌 17개: `Dockerfile`, `docker.yaml`, `MarkdownInlineTokens.svelte`, locale 14개.
- `docker.yaml`은 빌드 전에 Dockerfile을 고쳐 쓰던 단계를 없애고, upstream처럼 `NODE_OPTIONS`를 build arg로 넘긴다.
- locale은 upstream 것을 받은 뒤 `npm run i18n:parse`로 KOR-71 키를 복원했다. 64개 모두 upstream과 1줄만 다르다.
- fork 고유 변경은 모두 남아 있다. 릴리스 루틴 §12의 줄번호를 v0.14.3 기준으로 고치고, 빠져 있던 `middleware.py` 가드와 `actions.lock` 삭제를 추가했다.

### 검증

| 항목                                         | 결과                                                                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Vitest(`src`), 백엔드 가드, `ruff`, Prettier | PASS (25건, 7건)                                                                                        |
| RC 빌드와 fork 가드                          | 성공([run 52911403703](https://github.com/kwh8121/openwebui-service/actions/runs/52911403703))          |
| RC 로컬 게이트(축적 데이터)                  | **PASS**. upgrade 15건, head `a8c3e5f2d917`, integrity `ok`, `/health` 144초, 데이터 개수 변화 없음     |
| 가상 데이터 변환                             | 13개 항목 PASS. API 키 해시, 비활성·NULL 계정 보관, 자동화, 알림 이벤트, 고정 노트, 캘린더 알림, To-dos |
| 변환된 DB의 기능                             | 기존 API 키 동작, 보관 계정 로그인 거부, 쿠키 `HttpOnly`, `X-Forwarded-Proto: https`이면 `Secure`       |
| RC 이미지 안의 백엔드 pytest                 | 11 passed                                                                                               |
| PR #87 CI                                    | 모두 PASS                                                                                               |
| 최종 태그 로컬 게이트                        | **미실행**                                                                                              |

로컬에서 확인하지 않은 것: Google OAuth 로그인, 실제 HTTPS 세션 갱신, 모델 대화, RAG, 새 기능 화면.

### 배포 전에 소유자가 알아야 할 것

- 배포하면 모든 브라우저 사용자가 다시 로그인해야 한다. 사전 공지가 필요하다.
- API 키 해시화는 되돌릴 수 없다. 마이그레이션이 시작된 뒤의 롤백은 백업 복원뿐이다.
- `auth.active`가 참이 아닌 계정(NULL 포함)은 보관 처리돼 로그인할 수 없다. dispatch 전에 운영 DB에서 대상 수를 확인한다.
- [upstream #36889](https://github.com/open-webui/open-webui/issues/36889): 역할이 빈 메시지가 있는 채팅은 이어 쓸 때 `'role'` 오류가 난다. 현재 운영 버전에도 있고 v0.14.3에도 수정이 없다. 수정 커밋은 cherry-pick하지 않았고, 건수 확인을 가이드 §3.7에 넣었다.

### 다음 재개 지점

1. `./scripts/local-test.sh v0.14.3-kwh.1 --health-timeout 1800`으로 최종 태그 게이트를 실행한다. 이 데이터는 RC에서 이미 변환돼 upgrade는 0건이어야 한다. 끝나면 `--down`으로 내린다.
2. PASS이면 요청서 초안의 남은 자리표시(`@@…@@`)를 채워 `Production deployment request: v0.14.3-kwh.1` Issue를 라벨 `production-deploy`로 제출한다. 초안은 개발 머신의 `.omc/handoffs/v0.14.3-kwh.1/issue.md`에 있다(Git에 없음). `guide_commit`은 배포 가이드가 들어간 `main` SHA다.
3. 이 세션은 Linear에 접근하지 못해 계획·검증 이슈를 만들거나 고치지 않았다.

### 학습 사항

- 로컬에서 `vitest run`은 `tmp/node_modules-partial-20261109/`의 패키지 테스트까지 수집해 실패한다. `npx vitest run --passWithNoTests --dir src`로 한정한다.
- `backend/kwh_guard_tests`를 이미지 안에서 돌릴 때는 `src/lib/utils/kwh`도 `/app/src/lib/utils/kwh`에 마운트한다. 두 가드가 같은 JSON을 읽는다.
- `ENABLE_PERSISTENT_CONFIG=false`로 띄우면 로컬 임베딩 모델 때문에 PyTorch를 읽느라 이 PC에서 90초 넘게 기동하지 못한다. 저장된 설정은 `openai` 임베딩이라 해당하지 않는다.
- 로컬 게이트의 `Generating new WEBUI_SECRET_KEY`는 키 없이 새 컨테이너를 만들기 때문이다. 운영에서는 여전히 중단 기준이다.
