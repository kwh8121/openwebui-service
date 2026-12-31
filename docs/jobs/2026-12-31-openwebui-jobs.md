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
