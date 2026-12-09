
# 아키텍처 규칙

모듈러 모놀리스. 배포는 Spring Boot 하나, 내부는 도메인 단위. **모듈 하나 = 도메인 하나.**
루트 패키지 `com._2m2s.algomalgo` 아래에 `domain/<도메인>` 과 `global`. 이 규칙과 다르게 해야 하면 구현 전에 사람에게 묻는다.

## 도메인 소유권 (이 데이터·기능은 어느 도메인 것인가)
새 클래스를 어디에 둘지, 데이터를 어디서 가져올지 정할 때 쓴다. 코드만 봐서는 알 수 없다.

| 도메인 | 소유 |
| --- | --- |
| auth | OAuth 로그인, 인증 |
| git | GitHub 연동, 레포지토리 연결, Push 수집 |
| problems | 문제 정보 (프로그래머스, 백준) |
| solutions | 사용자 풀이, 풀이 비교, 코드 메모 |
| algorithms | 우리가 분류한 알고리즘 종류 |
| analysis | AI 풀이 분석 |
| recommend | 분석 후 추천 문제 |
| common | 알림, 설정 |
| dashboard, map | 화면 기준 **조합형**. 자기 테이블 없이 다른 도메인 Facade를 호출해 조합만 한다 |

- 기능 명세서의 도메인(AUTH, PUSH, COMPARE, COMMON 등)과 API 도메인은 1:1이 아니다. 예: COMPARE → solutions.

## 규칙
- **Controller**는 자기 도메인 Service만 호출한다. Repository도, 다른 도메인 Facade도 직접 부르지 않는다.
- **다른 도메인**은 그 도메인의 `facade`(와 facade가 돌려주는 `dto`)로만 쓴다. 다른 도메인의 service·repository·entity를 직접 쓰지 않는다.
- 도메인끼리 서로 부르는 순환 참조를 만들지 않는다.
- **Facade**는 Entity가 아니라 DTO를 반환한다. 업무 규칙은 Service에 두고 Facade는 전달만 한다.
- **Entity**를 API 응답으로 직접 내보내지 않는다.
- 업무 규칙(예: 본인 풀이만 조회, 타인 것은 NOT_FOUND)은 데이터를 소유한 도메인의 Service 안에 둔다.
- **`global`**에는 설정·공통 코드만 둔다. 업무 로직 금지. `global`은 `domain`을 참조하지 않는다.
- 오래 걸리는 일(Push 수집, AI 분석)은 요청 안에서 처리하지 않는다. 작업을 DB에 등록하고 바로 응답한 뒤 `@Async`가 처리한다. AI 분석 동시 최대 10건.

## 다른 도메인의 데이터가 필요할 때
1. 필요한 기능이 제공하는 도메인의 `facade/`에 있는지 본다. 있으면 그것만 호출한다.
2. 없으면 **제공하는 도메인의 facade에 메서드를 추가**해야 한다. 추가하기 전에 사람에게 확인받는다. 무엇을 밖에 내놓을지는 제공하는 쪽이 정한다.
3. 쓰는 쪽에서 남의 Repository를 주입하지 않는다.

```java
// solutions (제공하는 쪽)
@Component @RequiredArgsConstructor
public class SolutionFacade {
    private final SolutionService solutionService;
    public List<SolutionSummary> findByProblemIds(Long userId, List<Long> problemIds) {
        return solutionService.findByProblemIds(userId, problemIds); // 본인 풀이 규칙은 service 안에
    }
}
// map (쓰는 쪽)
@Service @RequiredArgsConstructor
public class MapService {
    private final SolutionFacade solutionFacade;            // 허용
    // private final SolutionRepository solutionRepository; // 금지
}
```

## 도메인 폴더 구조
모든 도메인이 같다. controller·service 같은 기술 역할이 아니라 **도메인으로 먼저 나눈다.**
```
domain/<도메인>/{controller, service, repository, entity, dto, facade, exception}
```

## API 경로와 컨트롤러
- 경로는 `/api/<도메인 이름>/...`. 도메인 이름 그대로, 단수·복수 바꾸지 않는다.
- 컨트롤러 매핑 경로는 API 명세서 경로와 글자 그대로 같게 쓴다.
- 컨트롤러는 경로 첫 단어와 같은 이름의 도메인 폴더에 둔다. 명세서 비고에 "컨트롤러는 ○○ 도메인"이 있을 때만 예외.