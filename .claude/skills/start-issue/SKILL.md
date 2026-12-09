---
name: start-issue
description: 이슈 번호를 받아 develop에서 브랜치를 만들어 이슈에 연결하고, Assignee·프로젝트 필드를 설정한 뒤 작업을 시작한다
argument-hint: "[이슈 번호]"
---

저장소: `2m-2s/algomalgo-backend`. 인자(`$ARGUMENTS`)가 이슈 번호다. 없으면 묻는다.

## 1. 이슈 읽기
1. `gh issue view $ARGUMENTS --json number,title,body,labels,state,assignees,milestone` 로 읽는다.
2. 이슈가 닫혀 있으면 멈추고 사람에게 묻는다 (팀 규칙: 수정사항은 새 이슈 또는 재오픈 후 동명 브랜치).
3. 본문에 기능 ID(`FUNC-…`)나 API ID(`API-…`)가 있으면 `docs/` 의 해당 파일을 읽는다 (AGENTS.md 규칙).

## 2. 브랜치 만들고 이슈에 연결
0. 먼저 `gh issue develop --list <번호> --repo 2m-2s/algomalgo-backend` 로 이 이슈에 연결된 브랜치가 있는지 확인한다. 있으면 새로 만들지 않고 `git fetch origin` 후 그 브랜치로 `git switch` 하고, 아래 3번(이슈 설정)으로 건너뛴다.
1. `git status` 가 깨끗한지 확인한다. 변경이 있으면 멈추고 알린다.
2. 브랜치 타입은 제목 태그로 정한다. `[FEAT]` feat, `[FIX]` fix, `[CHORE]` chore. 내용이 태그와 다르면(예: FIX인데 버그 수정이 아님) 사람에게 확인한다.
3. 이름은 `{타입}/#{번호}-{영문-소문자-하이픈}` (제목을 2~5단어 영어로).
4. `gh issue develop <번호> --repo 2m-2s/algomalgo-backend --name "<브랜치명>" --base develop --checkout`
   이 명령이 브랜치를 만들면서 이슈의 Development 에 연결한다.

## 3. 이슈 설정 (이미 값이 있는 항목은 건드리지 않는다)
- Assignee 가 비어 있으면 `gh issue edit <번호> --add-assignee @me`
- 프로젝트에 넣고 Status 를 진행 중(In progress 등, 옵션이 있으면)으로 바꾼다. 방법은 `/create-issue` 스킬의 "프로젝트 필드 지정"과 같다.
- Priority, Effort(조직 Issue fields) 가 비어 있으면 `/create-issue` 스킬의 "Priority, Effort 지정"과 "Priority, Effort 기준"으로 직접 정해 채우고, 정한 값과 한 줄 근거를 알린다. 값이 이미 있는지는 `gh api /repos/2m-2s/algomalgo-backend/issues/<번호>/issue-field-values` 로 확인한다.
- 이슈 Type 이 비어 있으면 chore → Task, feat → Feature, fix → Bug 로 지정한다 (없는 타입이면 건너뛴다).

## 4. 작업
- 이슈의 Todo 와 완료 조건을 기준으로 작업한다. 큰 작업은 CLAUDE.md 대로 Plan Mode 로 계획부터 보여 준다.
- 커밋은 AGENTS.md 의 `{이모지} {타입}: #{번호} - 내용` 형식으로 한다.
- 끝나면 `/open-pr` 을 쓰라고 안내한다. 푸시와 PR 은 이 스킬이 하지 않는다.
