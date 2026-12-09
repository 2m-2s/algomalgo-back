# API-AUTH-001 GitHub 로그인·탈퇴 취소 재인증·공개 저장소 권한 동의 시작

| 항목 | 내용 |
| --- | --- |
| Endpoint | /oauth2/authorization/github |
| Method | GET |
| 도메인 | AUTH |
| 인증 필요 | X |
| 성공 코드 | 302 Found |
| 기능 명세 | [FUNC-AUTH-001](../../features/auth/FUNC-AUTH-001.md), [FUNC-AUTH-008](../../features/auth/FUNC-AUTH-008.md) |

## 기능
요청 목적에 맞는 GitHub OAuth App 인증을 시작한다. 이미 로그인한 브라우저의 일반 로그인 요청은 서비스 홈으로 이동한다.

- 쓰는 곳: 비로그인 랜딩의 GitHub 로그인·탈퇴 취소 버튼, 저장소 연결 화면의 공개 저장소 권한 동의 버튼

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={SESSION_ID}` | 조건부 | 브라우저가 자동 전송한다. `REPOSITORY_CONNECT`는 유효한 서비스 로그인 세션이 필요하다. |

## Request
### Path / Query Parameter
| 필드 | 위치 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- | --- |
| purpose | Query | String | X | `LOGIN`(기본값), `WITHDRAWAL_CANCEL`(탈퇴 취소를 위한 GitHub 재인증), `REPOSITORY_CONNECT`(공개 저장소 연동 권한 동의). 그 외 값은 `INVALID_INPUT`. |

- Path Parameter는 없다. 인증 목적은 서버가 OAuth 인증 시도에 기록한다.

### Body
- 없음

## Response
### 응답 필드
**응답 Headers**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| Location | String | O | 목적에 맞는 GitHub OAuth 인증 URL 또는 이미 로그인한 브라우저가 이동할 서비스 홈 URL. |
| Set-Cookie | String | X | 인증 시도를 브라우저에 연결할 세션 쿠키를 새로 발급하거나 갱신할 때 반환한다. 유효한 로그인 세션으로 홈에 이동하는 경우 기존 세션을 유지한다. |

- Response Body: 없음

### 예시
**비로그인 브라우저에서 일반 로그인을 시작한 경우**

```txt
HTTP/1.1 302 Found
Location: https://github.com/login/oauth/authorize?client_id=GITHUB_CLIENT_ID&redirect_uri=https%3A%2F%2Fapp.example.com%2Flogin%2Foauth2%2Fcode%2Fgithub&state=OAUTH_STATE
Set-Cookie: SESSION=PRE_LOGIN_SESSION_ID; Path=/; HttpOnly; Secure; SameSite=Lax
```

**이미 로그인한 브라우저가 일반 로그인을 시작한 경우**

```txt
HTTP/1.1 302 Found Location: https://app.example.com/home
```

- URL은 예시다. 동일 출처 배포의 SESSION은 Domain을 지정하지 않는 호스트 전용 쿠키다. 운영 HTTPS 예시는 Path=/, HttpOnly, Secure, SameSite=Lax를 사용한다.

## 에러 응답
- `INVALID_INPUT`
- `UNAUTHORIZED`
- `SERVICE_UNAVAILABLE`
- 지원하지 않는 목적이나 저장소 장애 등으로 시작할 수 없으면 302 Found의 Location 쿼리에 공통 errorCode를 담는다. 로그인 및 탈퇴 취소 재인증 실패는 로그인 버튼이 있는 비로그인 랜딩에서 안내한다. 저장소 권한 동의는 유효한 서비스 세션이 있으면 저장소 설정 화면으로, 없으면 비로그인 랜딩으로 이동한다.

## 비고
1. GitHub OAuth App을 사용한다. LOGIN과 WITHDRAWAL_CANCEL의 권한 요청은 공개 프로필 확인 범위로 제한한다. 저장소 scope와 비공개 이메일 조회 scope는 두 흐름에서 요청하지 않는다. 로그인·재인증으로 받은 토큰을 저장소 연동용 자격증명으로 저장하지 않는다.
2. REPOSITORY_CONNECT는 저장소 연결 화면에서 명시적으로 시작한다. 유효한 본인 서비스 로그인 세션을 확인한 뒤 공개 저장소 scope인 public_repo를 요청한다. repo 등 비공개 저장소 접근 권한은 요청하지 않는다. 실제 연결 대상은 본인 소유의 개인 Public 저장소 한 개다.
3. OAuth 시도마다 일회성 state를 생성해 목적과 브라우저 세션에 결합해 Redis에 기록한다. 발급 후 5분이 지나면 만료한다. 동일 브라우저 세션에서는 목적과 관계없이 마지막으로 시작한 시도만 유효하다. 새 시도를 기록하면 같은 브라우저의 이전 미사용 시도와 이전 탈퇴 취소 확인 결과를 폐기한다. 이전 시도의 콜백을 거절할 때 현재 유효한 시도는 사용 처리하지 않는다.
4. 로그인된 브라우저의 LOGIN 또는 WITHDRAWAL_CANCEL 요청은 서비스 홈으로 302 Found 이동한다. GitHub 인증 시작이나 세션 교체 없이 현재 로그인 상태를 유지한다. REPOSITORY_CONNECT는 로그인한 브라우저가 실행하는 별도 경로다.
5. 시작 시에는 회원 상태나 연결을 변경하지 않는다. 콜백 검증과 목적별 결과는 [API-AUTH-002](../auth/API-AUTH-002.md)에서 처리한다. 저장소 권한 요청은 시작 시 계정과 서비스 로그인 세션에도 결합한다.
6. OAuth 인증 URL과 콜백 URL은 서버 설정을 사용한다. 홈·비로그인 랜딩·저장소 설정의 리다이렉트 목적지는 서버에서 고정하고, 요청으로 임의 외부 URL을 받지 않는다.
7. 운영 SESSION 쿠키 범위는 로그인 시작, 콜백, JSON API 및 쿠키 만료에서 일관되게 적용한다. OAuth 시도 보관 5분과 로그인 세션의 유휴 만료 5시간은 별도 규칙이다.
