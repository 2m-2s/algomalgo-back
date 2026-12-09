# auth 에러 코드

> auth 도메인이 정의한 에러 코드다. 다른 도메인의 API에서도 쓸 수 있다. 공통 코드와 이름·사용 규칙은 `docs/apis/conventions.md`를 따른다.
> 표를 고치면 같은 PR에서 `domain/auth/exception/AuthErrorCode` enum도 고친다.

| 코드 | HTTP | 메시지 | 언제 | 쓰는 API |
| --- | --- | --- | --- | --- |
| `LOGIN_SESSION_NOT_FOUND` | 404 | 종료할 로그인 세션을 찾을 수 없습니다. 목록을 다시 확인해 주세요. | 선택한 다른 세션이 없음, 만료·종료됨, 본인 계정이 아님, 요청한 세션 자신을 지정함. 이 중 무엇인지 구분해 알려 주지 않는다. | API-AUTH-008 |
| `WITHDRAWAL_CANCEL_UNAVAILABLE` | 확정 필요 | 확정 필요 | 탈퇴를 취소할 수 없음. 계정이 `WITHDRAWN`이 아니거나, 삭제 작업이 이미 `PURGING`으로 바뀌었거나, 재인증 결과가 이전 탈퇴의 삭제 작업을 가리킴 | API-AUTH-009 |

## GitHub OAuth 실패
- OAuth 실패는 JSON으로 응답하지 않는다. 서버에 설정된 로그인 화면으로 `302` 이동하고, 쿼리 파라미터 `errorCode`에 코드를 담는다.
- 쓰는 코드: 아래 OAuth 전용 코드, 그리고 원인에 맞게 `INVALID_INPUT`, `ACCOUNT_WITHDRAWN`, `SERVICE_UNAVAILABLE`, `INTERNAL_SERVER_ERROR`.
- OAuth 경로에서 Redis 조회에 실패하면 `errorCode=SERVICE_UNAVAILABLE`.

| 코드 | 메시지 | 언제 |
| --- | --- | --- |
| `GITHUB_AUTH_DENIED` | GitHub 인증이 취소되거나 거절되었습니다. 다시 로그인해주세요. | GitHub가 `access_denied`를 돌려줌 |
| `INVALID_OAUTH_STATE` | 로그인 요청이 만료되었거나 유효하지 않습니다. 다시 로그인해주세요. | `state` 누락·불일치, 저장된 OAuth 요청이 만료·없음·재사용 (Redis 장애는 제외) |
| `GITHUB_AUTH_FAILED` | GitHub 인증을 완료하지 못했습니다. 다시 로그인해주세요. | GitHub 토큰 교환·사용자 정보 조회 실패 (내부 DB·Redis 장애는 제외) |
| `GITHUB_PROFILE_INCOMPLETE` | GitHub 가입에 필요한 정보를 확인할 수 없습니다. GitHub 프로필의 필수 정보를 확인한 뒤 다시 로그인해 주세요. | 신규 회원 생성에 필요한 GitHub 프로필 정보가 없음 (API-AUTH-002) |
