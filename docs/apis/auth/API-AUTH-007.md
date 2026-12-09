# API-AUTH-007 로그인한 기기 목록 조회

| 항목 | 내용 |
| --- | --- |
| Endpoint | /api/auth/sessions |
| Method | GET |
| 도메인 | AUTH |
| 인증 필요 | O |
| 성공 코드 | 200 OK |
| 기능 명세 | [FUNC-AUTH-005](../../features/auth/FUNC-AUTH-005.md), [FUNC-AUTH-006](../../features/auth/FUNC-AUTH-006.md), [FUNC-AUTH-011](../../features/auth/FUNC-AUTH-011.md) |

## 기능
본인 계정으로 로그인한 유효한 브라우저 세션을 조회한다.

- 쓰는 곳: 계정 설정의 ‘로그인한 기기’ 목록

## Headers
| 이름 | 값 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cookie | `SESSION={SESSION_ID}` | O | 로그인 세션 (브라우저가 자동으로 보냄) |

## Request
### Path / Query Parameter
- 없음

### Body
- 없음

## Response
### 응답 필드
**응답 Headers**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| Cache-Control | String | O | `no-store`. 브라우저와 중간 캐시가 응답을 저장하지 않도록 한다. |

**응답 `data`**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `totalCount` | Number (Integer) | O | 유효 세션 수. `sessions.length`와 같다. |
| `sessions` | Array‹Object› | O | 본인 계정의 유효한 브라우저 세션 목록. 성공 응답에서는 현재 세션을 한 번 포함한다. |

**응답 `sessions[]`**

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `managementId` | String (UUID v4) | O | 세션별 관리용 ID. 다른 기기 개별 종료 대상 지정에 사용한다. |
| `osName` | String 또는 null | O | 표시용 OS 이름. 식별할 수 없으면 `null`. 화면은 이 항목에 ‘확인할 수 없음’을 표시한다. |
| `browserName` | String 또는 null | O | 표시용 브라우저 이름. 식별할 수 없으면 `null`. 화면은 이 항목에 ‘확인할 수 없음’을 표시. |
| `loggedInAt` | String (DateTime) 또는 null | O | 로그인 성공 시각. ISO 8601과 오프셋을 사용한다. 값이 없는 기존 세션에 한해 `null`. |
| `lastUsedAt` | String (DateTime) 또는 null | O | 마지막 인증된 접근 시각. ISO 8601과 오프셋을 사용한다. 값이 없는 기존 세션에 한해 `null`. 활성 이용 권한을 마지막으로 갱신한 시각과 별도다. |
| `isCurrent` | Boolean | O | 요청에 사용된 세션이면 `true`. 화면은 이 값으로 ‘이 기기’와 ‘지금 사용 중’을 표시한다. |

### 예시
```json
{
  "success": true,
  "code": null,
  "message": null,
  "data": {
    "totalCount": 2,
    "sessions": [
      {
        "managementId": "b4b40150-fc2b-41fe-aa23-e9b6cf121477",
        "osName": "Windows",
        "browserName": "Chrome",
        "loggedInAt": "2026-12-05T09:10:00+09:00",
        "lastUsedAt": "2026-12-05T16:42:00+09:00",
        "isCurrent": true
      },
      {
        "managementId": "6ac1c645-861f-4d82-b84c-9fda8e6831f0",
        "osName": "macOS",
        "browserName": "Safari",
        "loggedInAt": "2026-12-03T12:05:00+09:00",
        "lastUsedAt": "2026-12-04T18:25:00+09:00",
        "isCurrent": false
      }
    ]
  }
}
```

## 에러 응답
- 개별 에러 코드 없음

## 비고
1. 계정 ID는 요청을 인증한 세션에서 가져온다. 활성 이용 권한 없이 조회할 수 있다.
2. 조회 시점에 Redis에 존재하고 계정 상태·발급 버전이 유효하며 만료·폐기되지 않은 세션만 포함한다. 마지막 인증된 요청으로부터 유휴 5시간이 경과한 세션은 제외한다. 응답 구성 도중 현재 요청 세션이 무효화된 것으로 확인되면 공통 인증 오류를 반환한다.
3. 한 행은 로그인 세션 한 건이다. 동일 세션을 공유하는 여러 탭은 한 행으로, 다른 브라우저나 프로필에 발급된 별도 세션은 각각 표시한다. OS·브라우저 표시는 기기를 식별하는 기준으로 사용하지 않는다.
4. 이미 발급된 유효 세션에도 계정별 조회와 관리용 ID가 적용되도록 배포 시 데이터를 보강한다. 표시 정보가 누락돼도 행을 제공한다.
5. 관리용 ID는 인증용 원본 세션 ID와 별개다. 응답과 애플리케이션 로그에는 원본 세션 ID·쿠키 값을 남기지 않는다.
6. 현재 행은 별도 종료 버튼을 표시하지 않는다. 행별 종료는 [API-AUTH-008](../auth/API-AUTH-008.md), 현재 기기 종료는 [API-AUTH-004](../auth/API-AUTH-004.md), 전체 종료는 [API-AUTH-005](../auth/API-AUTH-005.md)로 연결한다. 행별 종료 성공 후 다시 조회해 목록을 갱신한다.
7. Redis 장애는 공통 장애 응답으로 반환한다. 기기 목록 조회는 활성 이용 권한을 획득·이전·갱신하지 않는다.
   활성 이용 권한이 유휴 5분으로 해제됐더라도 유효한 로그인 세션은 목록에 포함한다.
