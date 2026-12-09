# API 공통 규약

> 모든 API에 적용하는 규칙이다. API마다 다른 내용은 `docs/apis/<도메인>/API-<도메인>-<번호>.md`에 있다.
> 도메인 전용 에러 코드는 `docs/apis/<도메인>/error-codes.md`에 있다.

## 요청
- 모든 경로는 `/api`로 시작한다. 예외는 아래 "예외 경로" 두 가지뿐이다.
- 인증: 로그인 세션 쿠키. 세션은 Spring Session 기본 방식으로 Redis에 저장한다. 세션 ID는 암호화하지 않고, 세션 ID를 로그에 남기지 않는다.
- CSRF: 상태를 바꾸는 요청(POST·PUT·PATCH·DELETE)은 Spring Security CSRF 토큰을 확인한다. 서버는 `XSRF-TOKEN` 쿠키로 주고, 화면은 같은 값을 `X-XSRF-TOKEN` 헤더로 보낸다.
- 로그인·로그아웃 뒤에는 CSRF 토큰이 바뀔 수 있다. 현재 Spring Security 버전의 SPA용 CSRF 설정을 쓴다.
- 요청 본문: JSON(UTF-8), `Content-Type: application/json`.
- 필드·쿼리 파라미터 이름: camelCase (`solutionId`, `createdAt`). GitHub OAuth 콜백 파라미터만 GitHub 이름 그대로 (`error_description`).
- 날짜 파라미터: `yyyy-MM-dd`. 틀리면 `INVALID_DATE_FORMAT`.
- 활동 신호: 사용자가 직접 시작한 보호 조회·쓰기 요청만 `X-User-Activity: true` 헤더를 보낸다. 서버는 인증과 권한 검증을 통과한 요청에서만 이 헤더로 활성 이용 권한을 자동 획득·갱신한다. 자동 요청(폴링 등)은 헤더를 보내지 않는다. 이 헤더만으로 로그인, 접근 권한, 기기 전환을 승인하지 않는다.

### 예외 경로
| 경로 | 다른 점 |
| --- | --- |
| GitHub 로그인 `/oauth2/authorization/github`, 콜백 `/login/oauth2/code/github` | Spring Security 기본 경로. JSON 대신 `302`로 화면을 이동한다. 실패 코드와 처리는 `docs/apis/auth/error-codes.md`를 따른다. |
| GitHub Push 수신(webhook) | 세션·CSRF 확인을 하지 않고 `X-Hub-Signature-256` 서명으로 확인한다. 경로와 에러 코드는 Push 수신 API 명세를 따른다. |

### ID·시각 형식
| 항목 | 형식 | 예시 |
| --- | --- | --- |
| ID (`userId`, `solutionId` 등) | DB PK(`bigint`)를 숫자로 | `101` |
| 작업 ID (`jobId` 등 UUID PK) | UUID 문자열 | `"6f1c2b9e-8a3d-4c2e-9f1a-2b7c5d8e0f12"` |
| 로그인 세션 관리 ID (`managementId`) | 세션마다 따로 만든 UUID v4 문자열. 실제 세션 ID와 다르다. | `"6ac1c645-861f-4d82-b84c-9fda8e6831f0"` |
| 시각 | ISO 8601 + 오프셋, Java `OffsetDateTime` (DB `timestamptz`) | `"2026-11-04T10:15:00+09:00"` |
| 날짜 | `yyyy-MM-dd`, Java `LocalDate` | `"2026-11-04"` |

- 플랫폼 enum: `PROGRAMMERS`, `BAEKJOON` / 언어 enum: `JAVA`, `PYTHON`, `CPP`

## 응답
- 성공·에러 모두 `ApiResponse`(`success`, `code`, `message`, `data`)로 감싼다. GitHub OAuth 리다이렉트만 제외한다.
- 값이 없는 필드도 빼지 않고 `null`로 보낸다. 빈 목록은 `[]`.
- 성공: HTTP `200`, `success: true`, `code`·`message`는 `null`. 돌려줄 데이터가 없으면 `data: null`. `201`·`204`는 쓰지 않는다.
- 에러: `success: false`, `code`는 에러 코드, `message`는 에러 코드 표의 메시지, `data: null`.
- 커서 페이지 목록은 `CursorPageResponse`.

```json
{ "success": false, "code": "INVALID_DATE_FORMAT", "message": "날짜 형식이 올바르지 않습니다.", "data": null }
```

## 에러 처리 구조
- 에러 응답은 `GlobalExceptionHandler`(`@RestControllerAdvice`) 한 곳에서만 만든다. 다른 곳은 예외를 던지거나 넘기기만 한다.
- 컨트롤러·서비스: 해당 `ErrorCode`로 `BusinessException`을 던진다.
- 없는 경로·지원하지 않는 메서드(`NoResourceFoundException`, `HttpRequestMethodNotSupportedException`): `API_NOT_FOUND` 404. 405는 쓰지 않는다.
- Spring Security 401(`AuthenticationEntryPoint`)·403(`AccessDeniedHandler`)과 직접 만든 필터의 예외(계정 상태·동시 사용 확인, Redis 장애, GitHub 서명): `HandlerExceptionResolver`로 넘겨 `GlobalExceptionHandler`가 처리한다.
- 처리하지 못한 예외는 `INTERNAL_SERVER_ERROR`. Redis 등 내부 저장소 장애는 `SERVICE_UNAVAILABLE`.
- Redis 조회에 실패하면 로그인 성공으로 처리하지 않는다.
- 에러 응답에 인가 코드, 토큰, 다른 사용자 정보, GitHub 원본 오류 설명을 넣지 않는다.

## 에러 코드 규칙
- 이름은 대문자와 `_`만 쓴다.
  - 대상이 없음: `<대상>_NOT_FOUND` (예: `SOLUTION_NOT_FOUND`)
  - 입력 값 오류: `INVALID_<대상>` (예: `INVALID_DATE_FORMAT`)
  - 그 밖: 상황 그대로 (예: `CONCURRENT_SESSION`)
- 다른 사용자의 데이터에 접근하면 `<대상>_NOT_FOUND` 404로 응답한다. `403`과 `_FORBIDDEN` 코드는 쓰지 않는다. 데이터가 있다는 사실을 숨기기 위해서다.
- 이미 정한 코드의 의미는 바꾸지 않는다. 의미가 다르면 새 코드를 만든다.
- 에러 코드 표(이 파일과 `docs/apis/<도메인>/error-codes.md`)에 없는 코드는 쓰지 않는다.
- 코드를 추가·변경할 때는 표와 Java enum을 같은 PR에서 함께 고친다.
  - 공통 코드: 이 파일의 표 ↔ `global/error/GlobalErrorCode`
  - 도메인 코드: `docs/apis/<도메인>/error-codes.md` ↔ `domain/<도메인>/exception/<Domain>ErrorCode`
- API 명세에는 그 API에서 나는 에러 코드 이름만 적는다. 아래 공통 코드는 API 명세에 적지 않아도 해당 API에서 발생한다.
  - 인증이 필요한 API: `UNAUTHORIZED`, `ACCOUNT_WITHDRAWN`
  - 활성 이용 권한이 필요한 API: `CONCURRENT_SESSION`, `ACTIVE_SESSION_REQUIRED` (기기 목록 조회, 현재·다른·전체 기기 로그아웃, 현재 기기로 전환 API-AUTH-004·005·007·008·010은 제외)
  - 상태를 바꾸는 API(GitHub Push 수신 제외): `INVALID_CSRF_TOKEN`
  - 모든 API: `SERVICE_UNAVAILABLE`, `INTERNAL_SERVER_ERROR`
  - 없는 경로·메서드: `API_NOT_FOUND`

### 공통 에러 코드 (`GlobalErrorCode`)
| 코드 | HTTP | 메시지 | 언제 |
| --- | --- | --- | --- |
| `INVALID_INPUT` | 400 | 요청 값이 올바르지 않습니다. | 필수값 누락, 형식 오류 등 도메인 전용 코드가 없는 입력 오류 |
| `INVALID_DATE_FORMAT` | 400 | 날짜 형식이 올바르지 않습니다. | 날짜가 `yyyy-MM-dd`가 아님 |
| `UNAUTHORIZED` | 401 | 로그인이 필요합니다. | 로그인 세션이 없거나 만료됨 |
| `ACCOUNT_WITHDRAWN` | 403 | 탈퇴 처리된 계정입니다. | 탈퇴로 이용이 끝난 계정의 요청 |
| `INVALID_CSRF_TOKEN` | 403 | 요청이 만료되었습니다. 페이지를 새로고침한 뒤 다시 시도해주세요. | 상태를 바꾸는 요청에 CSRF 토큰이 없거나 틀림 |
| `API_NOT_FOUND` | 404 | 존재하지 않는 API입니다. | 없는 경로, 또는 경로는 있지만 지원하지 않는 메서드 |
| `CONCURRENT_SESSION` | 409 | 다른 기기에서 사용 중입니다. | 활성 이용 권한이 필요한 기능을 다른 기기가 쓰고 있음. 화면은 현재 기기로 전환할지 묻는다(API-AUTH-010). |
| `ACTIVE_SESSION_REQUIRED` | 409 | 확정 필요 | 보호 기능의 자동 요청(`X-User-Activity` 없음)에 유효한 권한 소유자가 없음. 프론트는 다음 사용자 동작까지 그 요청을 멈춘다. |
| `INTERNAL_SERVER_ERROR` | 500 | 일시적인 오류가 발생했습니다. 잠시 후 다시 시도해주세요. | 처리하지 못한 서버 예외 |
| `SERVICE_UNAVAILABLE` | 503 | 일시적으로 서비스를 이용할 수 없습니다. 잠시 후 다시 시도해주세요. | Redis 등 내부 저장소 장애 |

## 팀 합의 메모
- 풀이 5개 이하 여부는 각 API가 판단하지 않는다. 화면이 별도 "5개 이하 검토 API"를 먼저 호출한 뒤 실제 API를 부른다.
