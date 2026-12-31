# Open WebUI v0.14.0 ~ v0.14.3 업스트림 변경 참고

기준: [공식 v0.14.3 릴리스](https://github.com/open-webui/open-webui/releases/tag/v0.14.3) (`dd63cdd5ee1124ca10ac73bdea8fae7744dc5be5`, 2026-12-18). 2026-12-31 조회 시점의 최신 릴리스다. 이 문서는 upstream 변경과 알려진 위험만 기록한다. fork의 통합·배포 판정은 별도 증적을 따른다.

| 버전                                                                     | 공개일     | 성격                                                           |
| ------------------------------------------------------------------------ | ---------- | -------------------------------------------------------------- |
| [v0.14.0](https://github.com/open-webui/open-webui/releases/tag/v0.14.0) | 2026-12-07 | 팀 공유, 폴더 작업(Tasks), 자동화 개편, 캘린더, 도구 이름 변경 |
| [v0.14.1](https://github.com/open-webui/open-webui/releases/tag/v0.14.1) | 2026-12-17 | 아티팩트 저장, 캔버스, Home 위젯, 노트 링크·이력, 사용자 보관  |
| [v0.14.2](https://github.com/open-webui/open-webui/releases/tag/v0.14.2) | 2026-12-18 | 브라우저 로그인 방식 교체, 성능                                |
| [v0.14.3](https://github.com/open-webui/open-webui/releases/tag/v0.14.3) | 2026-12-18 | v0.14.2 로그인·스트리밍 결함 수정                              |

네 버전 모두 **보안 수정을 포함**하며, upstream은 가능한 한 빨리 올리라고 권고한다. 세부 내용은 CVE 할당 뒤 [Security Advisories](https://github.com/open-webui/open-webui/security)에 공개된다.

## 업그레이드에 영향을 주는 변경

### 로그인과 세션 (v0.14.2)

- **브라우저 사용자는 업그레이드 뒤 모두 다시 로그인해야 한다.** 토큰을 HTTP-only 쿠키에 보관하고 짧은 access token을 갱신하는 방식으로 바뀌었다.
- HTTPS로 접속하면 새 세션이 브라우저에 저장된 키에 묶인다(`ENABLE_BROWSER_SESSION_BINDING`, 기본 켜짐). HTTPS 여부는 `request.url.scheme`으로 판단하므로, **HTTPS를 처리하는 reverse proxy는 원래 scheme(`X-Forwarded-Proto`)을 전달해야 한다.** 전달하지 않으면 세션이 묶이지 않고 쿠키에 `Secure`가 붙지 않는다.
- 브라우저 세션의 최대 기간은 기본 4주다. `BROWSER_SESSION_MAX_AGE`가 없으면 `JWT_EXPIRES_IN`을 쓰고, 저장된 설정이 우선한다. `0`이나 `-1`은 더 이상 무기한이 아니라 `SESSION_MAX_AGE`(기본 90일)를 뜻한다.
- API 키 발급·교체와 새 기기 승인은 기본적으로 최근 5분 안의 본인 확인을 요구한다.
- 브라우저 로그인 응답에 토큰이 없다. 로그인 토큰을 복사해 쓰던 스크립트는 API 키로 옮겨야 한다.

### 데이터베이스

`v0.13.5` 대비 새 Alembic revision은 15개다(`5e7a2c9d4b13` → `a8c3e5f2d917`). upstream은 백업을 권고하고 구·신 버전 혼재를 금지한다.

| 순서 | revision       | 내용                                               | 기존 데이터 변경 |
| ---- | -------------- | -------------------------------------------------- | ---------------- |
| 1    | `c4e1a7f9b2d3` | `memory.folder_id`                                 | 없음             |
| 2    | `68fed817af47` | 자동화를 `triggers`·`action` 구조로 변환           | 있음             |
| 3    | `7a0951ce0fe5` | 자동화 만료 시각                                   | 없음             |
| 4    | `59d393357c0c` | 알림 이벤트 이름 변경                              | 있음             |
| 5    | `96798982c779` | 팀 테이블                                          | 없음             |
| 6    | `b7e4c2a9d1f3` | 채팅 체크리스트를 To-dos로 변경                    | 있음             |
| 7    | `d8f2a6c41e7b` | 폴더 작업(Tasks)                                   | 없음             |
| 8    | `8c91f49f5dfb` | 캘린더 알림 시각                                   | 있음             |
| 9    | `3b7e1c9a5f20` | **API 키를 SHA-256 해시로 교체**                   | 있음, 비가역     |
| 10   | `b475faffe76a` | **`auth.active`를 없애고 비활성 계정을 보관 처리** | 있음             |
| 11   | `99c4f364b9c2` | 노트 링크·이력                                     | 없음             |
| 12   | `c4a9e2f71b36` | 캔버스                                             | 없음             |
| 13   | `e3b7a1c95d24` | 아티팩트                                           | 없음             |
| 14   | `7d2f4b9c1e60` | 고정 항목                                          | 있음             |
| 15   | `a8c3e5f2d917` | 일회용 nonce                                       | 없음             |

- `3b7e1c9a5f20`은 downgrade가 비어 있다. 이전 버전은 해시된 키를 읽지 못하므로 **이미지만 되돌리는 롤백은 불가능하고 DB 복원이 필요하다.** 기존 API 키 자체는 업그레이드 뒤에도 동작하며, 화면에는 끝 네 자리만 보인다.
- `b475faffe76a`는 `auth.active`가 참이 **아닌** 계정을 모두 보관한다. 값이 비어 있는 계정도 포함되며, 보관된 계정은 로그인할 수 없다.

### 도구·Function·연동

- Workspace 도구 메서드와 Function hook은 `async def`여야 한다. 불러올 때 대부분 자동 변환한다. 클래스 안에서 `self.이름()`으로 직접 호출하는 메서드, decorator가 붙은 메서드, 값을 반환하는 generator는 변환하지 않으며, 로드 오류에 메서드 이름이 나온다.
- 내장 도구 이름이 대거 통합됐다(예: `create_task`·`update_task` → `manage_task`, `write_note` → `manage_note`, `view_knowledge_file` → `view_file`). 도구 이름을 적어 둔 시스템 프롬프트나 연동은 확인이 필요하다.
- webhook 이벤트 이름이 바뀌었다(예: `chat.finished` → `chat.response_completed`). 저장된 구독은 이전된다.
- 백그라운드 생성 API가 `/api/v1/tasks`에서 `/api/v1/system_model`로 옮겨졌다.
- OpenAI Responses·embeddings API는 모르는 모델 ID에 오류를 낸다. 첫 연결로 넘기던 동작이 없어졌다.
- 도구 결과의 기본 한도가 100,000자다(`TOOL_OUTPUT_MAX_CHARS`).
- 문서 관련 환경 변수에서 `RAG_` 접두사가 빠졌다. 기존 이름도 계속 동작한다.

### 화면과 동작

- 구형 `.doc`·`.ppt`는 내장 문서 변환기로 업로드할 수 없다. `.docx`·`.pptx`로 저장하거나 외부 추출기를 써야 한다.
- Machine의 "Open WebUI Access"는 기본으로 꺼진다. 저장된 설정이 없던 기존 연결도 꺼진다.
- 공유 폴더 안의 채팅에서 assistant가 만드는 노트·자동화는 기본적으로 그 폴더에 저장돼 폴더 구성원이 볼 수 있다.
- 폴더 메모리는 폴더 구성원과 공유된다. v0.13.5에는 `memory.folder_id`가 없으므로 **v0.13.5에서 올리면 기존 메모리는 모두 개인용으로 남는다.** upstream의 사전 삭제 안내는 v0.14.0을 거친 설치에만 해당한다.
- 캔버스와 아티팩트는 기본으로 켜지며, 공유와 링크 게시 권한이 따로 있다.
- 채팅의 "Artifacts" 탭은 "Preview"로, 인용의 "Preview" 탭은 "Source"로 이름이 바뀌었다. Her 테마는 삭제됐다.

## 알려진 upstream 위험 (2026-12-31 조회)

- [#36889](https://github.com/open-webui/open-webui/issues/36889): 역할(`role`)이 비어 있는 메시지가 대화 경로에 있는 오래된 채팅은 새 메시지를 보낼 때 `'role'` 오류로 실패한다. `5e7a2c9d4b13` 변환이 만든 상태라 **v0.13.5와 v0.14.3에 모두 있다.** 수정(`c9a7bac30`)은 dev에만 있다. 사용자나 채팅에 시스템 프롬프트를 설정하면 피할 수 있다.
- [#37301](https://github.com/open-webui/open-webui/issues/37301): OAuth 세션이 갱신된 뒤에는 로그아웃해도 인증 제공자의 SSO 세션이 남을 수 있다(열림).
- [#37168](https://github.com/open-webui/open-webui/issues/37168): 2,500줄 정도의 긴 메시지가 있는 채팅을 다시 열면 브라우저가 몇 초 멈춘다(열림).
- [#36927](https://github.com/open-webui/open-webui/issues/36927): 사이드바에서 채팅을 지우면 불러온 이전 목록이 첫 60개로 돌아간다(열림).

## 검증 초점

1. 축적 데이터에서 마이그레이션 15건, `alembic current == heads`, 기존 채팅 열람·이어쓰기.
2. API 키 해시 변환 뒤 기존 키 동작, 비활성 계정의 보관 처리, 자동화·알림 변환.
3. OAuth 로그인과 세션 유지, reverse proxy의 `X-Forwarded-Proto` 전달.
4. 기존 도구·Function의 `async` 변환과 로드 오류.
5. KOR-71 안내 문구, Koreatimes 브랜드, 추천 프롬프트 기본값 등 fork carryover.
