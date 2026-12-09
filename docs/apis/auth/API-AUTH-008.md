# API-AUTH-008 선택한 다른 기기에서 로그아웃

| 항목 | 내용 |
| --- | --- |
| Endpoint | /api/auth/sessions/{managementId} |
| Method | DELETE |
| 도메인 | AUTH |
| 인증 필요 | O |
| 성공 코드 | 200 OK |
| 기능 명세 | [FUNC-AUTH-005](../../features/auth/FUNC-AUTH-005.md), [FUNC-AUTH-006](../../features/auth/FUNC-AUTH-006.md), [FUNC-AUTH-010](../../features/auth/FUNC-AUTH-010.md) |

## 기능
본인 계정의 다른 브라우저 세션 한 건을 개별 종료한다.

- 쓰는 곳: ‘로그인한 기기’ 목록의 다른 기기 행에 있는 ‘로그아웃’ 버튼

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={SESSION_ID}` | O | 브라우저가 현재 로그인 세션의 쿠키를 전송한다. |
| X-XSRF-TOKEN | `{CSRF_TOKEN}` | O | `XSRF-TOKEN` 쿠키에 발급된 값을 요청 헤더에 포함한다. |

## Request
### Path / Query Parameter
| 필드 | 위치 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- | --- |
| `managementId` | Path | String (UUID v4) | O | [API-AUTH-007](../auth/API-AUTH-007.md)에서 받은 관리용 ID. 인증 쿠키의 세션 ID와 다른 값이다. |

### Body
- 없음

## Response
### 응답 필드
**응답 `data`**
- null

### 예시
```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": null
}

```

## 에러 응답
- `INVALID_INPUT`
- `LOGIN_SESSION_NOT_FOUND`

공통 인증·CSRF·서버 오류는 공통 문서의 「3. 공통 에러 규칙」을 따른다.

## 비고
1. 유효한 본인 로그인 세션과 CSRF 토큰으로 호출한다. 활성 이용 권한은 필요하지 않다.
2. 관리용 ID 형식을 검증하고, 서버에서 대상 세션의 소유 계정과 요청 계정이 일치하며 요청 세션과는 다른지 확인한다. 잘못된 UUID 형식은 `INVALID_INPUT`으로 응답한다. 없는 대상, 타인 계정 대상, 이미 만료·종료된 대상, 요청 세션을 가리키는 대상은 동일한 `LOGIN_SESSION_NOT_FOUND`로 응답한다.
3. 대상 세션만 Redis에서 무효화한다. 해제 시점에 대상 세션이 소유한 활성 이용 권한만 해제한다. 그 전에 다른 세션으로 권한이 이전됐다면 새 소유자의 권한을 유지한다.
4. 대상 세션의 폐기를 확인하면 성공으로 응답한다.
   요청 처리 중 관련 Redis 인덱스와 관리용 ID를 가능한 범위에서 정리하고 실패분을 재시도한다.
   폐기를 확인하지 못한 저장소 장애에는 공통 오류를 반환한다.
   진행 중인 세션 갱신으로 폐기된 세션이 복구되지 않도록 하고, 이전 ID로 재시도해도 새로 발급된 세션에는 영향을 주지 않는다.
5. 호출 브라우저의 인증 상태와 쿠키를 유지한다. 대상 브라우저의 새 인증 요청은 거부한다.
   대상 브라우저는 공통 UNAUTHORIZED를 받으면 비로그인 랜딩으로 이동하고, 재로그인에 성공하면 홈으로 이동한다.
   무효화 전에 서버가 이미 승인한 쓰기는 [FUNC-AUTH-005](../../features/auth/FUNC-AUTH-005.md)의 종료 시점 정책에 따라 완료할 수 있다.
6. 화면은 성공 또는 `LOGIN_SESSION_NOT_FOUND` 응답 뒤 목록을 다시 조회한다. `LOGIN_SESSION_NOT_FOUND`는 개별 종료 성공과 구분한다. 조회나 종료에 실패했을 때는 실패 상태를 안내한다.
7. 계정의 `session_version`, 대상 외 세션, 풀이·분석·지도 기록, GitHub 로그인 및 Repository 연결은 유지한다.
