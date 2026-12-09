# API-AUTH-002 GitHub OAuth 콜백을 검증하고 로그인·탈퇴 취소 재인증·공개 저장소 권한 동의 결과를 처리

| 항목 | 내용 |
| --- | --- |
| Endpoint | /login/oauth2/code/github |
| Method | GET |
| 도메인 | AUTH |
| 인증 필요 | X |
| 성공 코드 | 302 Found |
| 기능 명세 | [FUNC-AUTH-001](../../features/auth/FUNC-AUTH-001.md), [FUNC-AUTH-002](../../features/auth/FUNC-AUTH-002.md), [FUNC-AUTH-003](../../features/auth/FUNC-AUTH-003.md), [FUNC-AUTH-006](../../features/auth/FUNC-AUTH-006.md) |

## 기능
GitHub OAuth 응답을 검증하고 서버가 기록한 인증 목적에 따라 가입·로그인, 탈퇴 취소 재인증, 저장소 권한 저장을 처리한다.

- 쓰는 곳: GitHub OAuth App 콜백

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={SESSION_ID}` | O | OAuth 시작 시 저장한 인증 시도를 확인하는 쿠키. 저장소 권한 동의는 시작 시 사용한 유효한 서비스 로그인 세션을 확인한다. |

## Request
### Path / Query Parameter
| 필드 | 타입 | 필수 | 제약 | 설명 |
| --- | --- | --- | --- | --- |
| code | String | 조건부 | 성공 콜백에서 필수, 일회용, `error`와 함께 받을 수 없음 | GitHub가 발급한 일회용 인가 코드 |
| state | String | O | 브라우저에 결합된 가장 최근 미사용 인증 시도와 일치하고 발급 시각에서 5분이 지나기 전이어야 한다. | 누락·불일치·만료·재사용은 거절한다. |
| error | String | 조건부 | 실패·취소 콜백에 전달되며 code와 함께 받을 수 없다. `code`와 함께 받을 수 없음 | GitHub 오류 식별자 |
| error_description | String | X | 오류 발생 시에도 생략될 수 있음 | GitHub 원본 오류 설명. 사용자에게 전달하지 않는다. |
| error_uri | String | X | 오류 발생 시에도 생략될 수 있음 | GitHub가 전달하는 오류 안내 URL. 사용자에게 전달하지 않는다. |

- 콜백에서 요청 목적이나 사용자 ID를 받지 않는다. 목적은 서버에 저장된 인증 시도에서 읽는다. GitHub 제공 파라미터는 원문 이름을 사용한다.

**요청 예시** (GitHub가 브라우저를 아래의 주소로 이동)

```txt
GET /login/oauth2/code/github?code=GITHUB_AUTHORIZATION_CODE&state=OAUTH_STATE
Cookie: SESSION=PRE_LOGIN_SESSION_ID
```

### Body
- 없음

## Response
### 응답 필드
**응답 Headers**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| Location | String | O | 인증 목적별로 서버에 설정된 다음 화면 URL. |
| Set-Cookie | String | 조건부 | LOGIN 성공 시 갱신된 로그인 세션 쿠키. WITHDRAWAL_CANCEL은 취소 확인용 비로그인 세션을 유지하거나 갱신한다. REPOSITORY_CONNECT는 현재 로그인 세션을 유지한다. |

| 인증 목적 | 성공 시 이동 화면 | 처리 결과 |
| --- | --- | --- |
| LOGIN | 서비스 홈 | 신규 가입 또는 기존 계정 로그인 후 새 로그인 세션 발급 |
| WITHDRAWAL_CANCEL | 비로그인 랜딩에서 제공하는 탈퇴 취소 확인 화면 | 현재 브라우저에 본인 확인 결과만 연결 |
| REPOSITORY_CONNECT | 저장소 설정 화면 | 저장소 연동용 GitHub 권한 확보. 이후 연결 API 호출 |

**응답 `code`**
- 없음. (공통 JSON 응답 필드인 `success`, `code`, `message`, `data`를 반환하지 않는다.)

- Response Body: 본문 없음. 성공·실패 모두 화면 이동용 302 Found 응답을 사용한다.

### 예시
```txt
HTTP/1.1 302 Found 
Location: https://app.example.com/home 
Set-Cookie: SESSION=AUTHENTICATED_SESSION_ID; Path=/; HttpOnly; Secure; SameSite=Lax
```

- 일반 로그인 성공 예시다. URL은 예시이며 SESSION은 동일 출처 배포의 호스트 전용 쿠키다.

## 에러 응답
OAuth 실패 리다이렉트의 `errorCode`

GitHub OAuth 실패 시 `302 Found`로 리다이렉트하고, `Location` URL의 쿼리 파라미터 `errorCode`로 실패 원인을 전달한다. 일반 로그인·탈퇴 취소 재인증 실패 또는 인증 목적을 확인할 수 없는 경우에는 비로그인 랜딩으로 이동한다. 저장소 권한 동의에 실패한 경우, 유효한 로그인 세션이 있으면 저장소 설정 화면으로 이동하고 세션이 없거나 만료됐으면 비로그인 랜딩으로 이동한다.

- `INVALID_INPUT`
- `INVALID_OAUTH_STATE`
- `GITHUB_AUTH_DENIED`
- `GITHUB_AUTH_FAILED`
- `GITHUB_PROFILE_INCOMPLETE`
- `ACCOUNT_WITHDRAWN`
- `WITHDRAWAL_CANCEL_UNAVAILABLE`
- `GIT_REPOSITORY_AUTHORIZATION_REQUIRED`
- `UNAUTHORIZED`
- `SERVICE_UNAVAILABLE`
- 화면은 GitHub 조회의 일시 실패, 사용자 권한 미동의, 가입 필수 정보 누락을 구분한다. 각각 다시 시도, 권한 재동의, 누락 정보 확인으로 안내한다.

## 비고
1. [API-AUTH-001](../auth/API-AUTH-001.md)에서 저장한 브라우저 결합 정보와 state를 확인한다. 가장 최근의 유효한 시도만 원자적으로 한 번 소모한다. code와 error가 모두 있거나 모두 없으면 INVALID_INPUT으로 처리한다. access_denied는 GITHUB_AUTH_DENIED, 토큰 교환·사용자 조회 장애는 GITHUB_AUTH_FAILED, 내부 저장소 장애는 SERVICE_UNAVAILABLE로 처리한다.
2. 정상 인가 코드로 확인한 GitHub 고유 ID를 users.github_id와 대조한다. 이메일이나 GitHub 계정 이름은 계정 식별이나 병합에 사용하지 않는다.
3. LOGIN에서 동일 GitHub ID의 회원이 없으면 새 회원을 생성한다. 물리 삭제가 완료돼 이전 계정 행이 제거된 경우 새 계정으로 가입하며, 이전 기록은 새 계정에 연결하지 않는다. 신규 회원에는 GitHub ID·계정명(login)·이미지(avatar_url)가 필수이며 초기 닉네임은 계정명이다. 필수값이 누락되면 GITHUB_PROFILE_INCOMPLETE로 안내하고 회원과 로그인 세션을 만들지 않는다. 이메일은 공개 프로필에서 공개가 확인된 값이 있을 때만 선택 저장하고, 없으면 null로 둔다. 비공개 이메일 조회 권한을 요청하거나 이메일 유무로 가입을 제한하지 않는다.
4. LOGIN의 기존 회원은 ACTIVE만 허용한다. WITHDRAWN과 PURGING에는 ACCOUNT_WITHDRAWN을 안내한다. 로그인에 성공한 기존 회원의 GitHub 계정명과 이미지는 유효한 새 값으로 갱신한다. 해당 필드의 새 값이 누락되면 기존 저장값을 유지한다. 서비스 닉네임은 기존 값을 유지한다.
5. LOGIN 성공 시 세션 ID를 갱신하고 Redis에 사용자 ID·발급 시점의 session_version·별도 managementId·시각·기기 표시 정보를 기록한다. 마지막 인증된 요청부터 유휴 상태가 5시간 지속되면 세션을 만료한다. 활성 이용 권한은 첫 사용자 동작의 보호 요청에서 처리한다. 홈 도착 후 첫 상태 변경 요청 전에는 공통 SPA CSRF 규칙에 따라 새 토큰을 준비한다.
6. WITHDRAWAL_CANCEL은 확인된 GitHub ID의 계정이 WITHDRAWN이고 삭제 처리가 시작되지 않았을 때만 성공한다. 현재 브라우저의 비로그인 세션에 취소 확인 전용 검증 결과를 일회용으로 보관하고 확인 화면으로 이동한다. 유효 기한은 최초 재인증 시도의 서버 만료 시각까지로 한다. 계정 복구, 신규 가입, 서비스 로그인 세션 발급은 여기에서 하지 않는다. 사용자가 확인 화면에서 직접 동작해야 [API-AUTH-009](../auth/API-AUTH-009.md)가 취소를 처리한다.
7. REPOSITORY_CONNECT는 시작 때와 같은 유효한 서비스 로그인 세션·계정인지 재확인하고, 새 OAuth 토큰의 GitHub ID가 그 계정의 github_id와 같은지 비교한다. public_repo 동의를 확인하고 허용한 범위를 넘는 저장소 권한을 가진 토큰은 연동용으로 저장하지 않는다. 연동 토큰은 서버에 별도로 저장하며, 로그인·재인증 토큰으로 기존 연동 자격증명을 대체하지 않는다. 이 콜백에서 저장소 연결이나 수집 작업을 시작하지 않는다. 화면은 저장소 설정으로 돌아와 연결·변경·재연결 요청을 실행한다.
8. 토큰 교환 중 다른 인증 시도가 시작되면 앞선 시도의 결과가 늦게 저장되지 않도록 최종 처리 시에도 최신 시도 여부를 확인한다. 세션 만료나 계정 상태 변경이 있으면 처리 시점에 유효성을 다시 확인한다. 저장소 동의만으로 로그인 세션을 발급하거나 다른 기기의 활성 이용 권한을 가져오지 않는다.
