# API-AUTH-003 로그인한 사용자의 프로필 정보를 조회하는 API

| 항목 | 내용 |
| --- | --- |
| Endpoint | /api/me |
| Method | GET |
| 도메인 | AUTH |
| 인증 필요 | O |
| 성공 코드 | 200 OK |
| 기능 명세 | [FUNC-AUTH-004](../../features/auth/FUNC-AUTH-004.md), [FUNC-AUTH-005](../../features/auth/FUNC-AUTH-005.md), [FUNC-COMMON-005](../../features/common/FUNC-COMMON-005.md) |

## 기능
로그인한 본인의 프로필 정보를 조회한다. 화면 진입 시 로그인 상태 확인용으로도 쓴다

- 쓰는 곳: 모든 로그인 화면, Sidebar

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={SESSION_ID}` | O | 로그인 시 발급된 세션 쿠키. 브라우저가 자동 전송한다. |

## Request
### Path / Query Parameter
- 없음

### Body
- 없음

## Response
### 응답 필드
**응답 `data`**

| 필드 | 타입 | 설명 | ERD (`users`) |
| --- | --- | --- | --- |
| `userId` | Number | 서비스 회원 ID | `id` |
| `githubLogin` | String | GitHub 계정 이름 | `github_login` |
| `nickname` | String | 닉네임 | `nickname` |
| `profileImageUrl` | String | 프로필 이미지 URL | `user_img_url` |

### 예시
```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": {
    "userId": 12,
    "githubLogin": "algomalgo-user",
    "nickname": "알고맵",
    "profileImageUrl": "https://avatars.githubusercontent.com/u/12345678?v=4"
  }
}
```

## 에러 응답
- 개별 에러 코드 없음

## 비고
- 조회만 하며 프로필이나 계정 정보를 바꾸지 않는다. (AC-AUTH-004-03)
- 조회에 실패하면 빈 프로필로 성공 처리하지 않고 에러로 응답한다. ([FUNC-AUTH-004](../../features/auth/FUNC-AUTH-004.md))
- 로그인 세션으로 사용자를 식별하며, 해당 사용자 본인의 프로필만 반환한다. 조회 대상의 사용자 ID를 요청으로 받지 않는다.
- 응답에는 서버에 저장된 프로필을 담는다. GitHub 계정명과 프로필 이미지는 일반 재로그인 때 [API-AUTH-002](../auth/API-AUTH-002.md)가 갱신하며, 이 조회 요청은 GitHub에 접속하거나 프로필을 갱신하지 않는다.
- 사이드바에서는 nickname과 profileImageUrl을 표시한다. githubLogin과 userId는 기존 응답 계약대로 제공한다. 이메일 필드는 응답에 포함하지 않는다.
- 프런트는 로그인 세션이 만료되어 공통 UNAUTHORIZED를 받으면 로그인 사용자 정보와 보호 데이터를 정리하고 비로그인 랜딩으로 즉시 이동한다. 다시 로그인하면 홈으로 이동한다.
