# API-AUTH-009 본인 탈퇴 취소 확정

| 항목 | 내용 |
| --- | --- |
| Endpoint | /api/auth/withdrawal/cancel |
| Method | POST |
| 도메인 | AUTH |
| 인증 필요 | X |
| 성공 코드 | 200 OK |
| 기능 명세 | [FUNC-AUTH-002](../../features/auth/FUNC-AUTH-002.md), [FUNC-AUTH-008](../../features/auth/FUNC-AUTH-008.md), [FUNC-AUTH-009](../../features/auth/FUNC-AUTH-009.md) |

## 기능
GitHub로 본인 확인을 완료한 사용자가 삭제 작업 시작 전의 탈퇴 요청을 취소한다.

- 쓰는 곳: 비로그인 랜딩의 탈퇴 취소 확인 화면에 있는 최종 확인 버튼

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={PRE_LOGIN_SESSION_ID}` | O | AUTH-002가 같은 브라우저에 연결한 탈퇴 취소 재인증 결과를 확인한다. |
| X-XSRF-TOKEN | `{CSRF_TOKEN}` | O | 공통 SPA 방식으로 취소 확인 화면에서 준비한 CSRF 토큰. |

## Request
### Path / Query Parameter
- 없음

### Body
- 없음

## Response
### 응답 필드
**응답 Headers**

| 필드 | 타입 | 필수 | 설명 | ERD(테이블) |
| --- | --- | --- | --- | --- |
| `Set-Cookie` | String | O | 취소 확인용 세션을 만료한다. 예시 `SESSION=; Max-Age=0; Path=/; HttpOnly; Secure; SameSite=Lax`. `Domain`을 지정하지 않는다. | 해당 없음 |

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
- `WITHDRAWAL_CANCEL_UNAVAILABLE`
- 확인용 세션이 없거나 만료됐으면 공통 `UNAUTHORIZED`를 반환한다.
  CSRF 토큰이 유효하지 않으면 공통 `INVALID_CSRF_TOKEN`을 반환한다.
  내부 저장소 장애로 취소 여부를 확인할 수 없으면 공통 장애 응답을 반환한다.

## 비고
1. 비로그인 랜딩에서 `purpose=WITHDRAWAL_CANCEL`로 GitHub 재인증을 완료한 뒤, 화면에서 사용자가 탈퇴 취소를 명시적으로 확인했을 때만 호출한다. 재인증 결과는 현재 브라우저 세션과 GitHub ID 및 당시의 삭제 대기 작업 ID에 결합하며, 외부 요청으로 사용자 ID·GitHub ID·작업 ID를 받지 않는다.
2. 서버는 확인용 세션의 일회성 재인증 결과와 CSRF 토큰을 확인한다. 확인용 재인증은 일반 로그인이나 내부 기능 접근에 사용할 수 없다. 같은 브라우저가 이미 일반 로그인 세션을 가진 상태라면 그 세션을 취소용으로 사용하지 않는다.
3. 삭제 배치와 같은 DB 보호 규칙으로 대상 계정 및 해당 삭제 작업을 잠그거나 조건부 갱신한다. 현재 계정이 `WITHDRAWN`이고 지정된 삭제 대기 작업이 시작되지 않은 경우에만, 동일한 트랜잭션에서 계정을 `ACTIVE`로 바꾸고 `withdrawn_at`을 비우며 취소된 대기 작업을 제거한다. 배치가 먼저 `PURGING`으로 전환했거나 재인증 결과가 이전 탈퇴의 작업을 가리키면 `WITHDRAWAL_CANCEL_UNAVAILABLE`을 반환한다.
4. DB 변경이 확정된 뒤 재인증 결과를 소모·정리하고 쿠키를 만료한다. DB 변경이 끝난 이전 요청을 재실행해도 기존 세션·이전 작업을 되살리거나 새 탈퇴에 영향을 주지 않는다. 응답이 유실되어도 정상 로그인으로 현재 계정 이용 가능 여부를 확인할 수 있다.
5. 성공 후 새 서비스 로그인 세션을 발급하지 않는다. 프런트는 확인용 화면 상태를 정리하고 비로그인 랜딩으로 이동해 취소 완료를 알린다. 이후 사용자가 일반 GitHub 로그인을 다시 진행한다.
6. `account_deletion_jobs.confirmed_at + 120시간`은 배치 처리 후보가 되는 기준이다. 취소 가능 여부의 경계는 삭제 작업의 실제 시작을 표시하는 `PURGING` 전환이다. 복구되는 범위는 삭제가 시작되지 않은 계정과 그 데이터이며 외부 저장소 연동 상태는 GIT의 기존 검증 규칙을 따른다.
