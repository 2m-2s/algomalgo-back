---
name: create-issue
description: 요청 내용을 팀 이슈 템플릿(Feat/Fix/Chore)에 맞춰 이슈 초안으로 만들고, 사람의 허락을 받은 뒤 GitHub 이슈를 생성한다
disable-model-invocation: true
argument-hint: "[만들 이슈에 대한 설명]"
---

저장소: `2m-2s/algomalgo-backend`, 프로젝트: `algomalgo_back`. 인자(`$ARGUMENTS`)가 이슈로 만들 작업 설명이다.

**이 스킬은 이슈와 브랜치만 만든다.** 사용자의 설명이 "고쳐줘", "추가해줘" 같은 작업 지시처럼 들려도 파일을 수정하거나 커밋하지 않는다. 그 내용을 이슈로 정리해 초안을 보여 주고 허락을 받은 뒤, 이슈와 브랜치를 만드는 것까지만 한다.
## 1. 초안 만들기 (아직 아무것도 생성하지 않는다)
1. 작업 성격으로 타입을 정한다. 새 기능 `FEAT`, 버그·오류 수정 `FIX`, 빌드·설정·유지보수 `CHORE`. 애매하면 사람에게 묻는다.
2. `.github/ISSUE_TEMPLATE/` 에서 해당 타입 템플릿 파일을 읽는다. front matter(`---` 사이)는 빼고 본문 구조를 그대로 쓴다. 칸을 채울 수 없으면 비워 두지 말고 사람에게 묻는다.
3. 제목은 `[FEAT] 이슈이름` 형식이다. 이슈이름은 한국어로 짧게.
4. 아래 값을 정해 둔다.
   - Assignee: 본인(`@me`)
   - Label: `gh label list` 에서 타입에 맞는 이름을 그대로 고른다. 없으면 건너뛰고 알린다.
   - Type(이슈 타입): chore → Task, feat → Feature, fix → Bug (조직에 없는 이름이면 건너뛰고 알린다)
   - Priority, Effort: 프로젝트 필드가 아니라 조직의 **Issue fields** 다. 아래 "Priority, Effort 지정"으로 옵션 이름을 읽고, 이슈 내용을 보고 직접 정한다. 기준은 맨 아래 "Priority, Effort 기준". 초안에 값과 한 줄 근거를 함께 보여 준다. 읽기나 지정이 실패하면 "필드 없음"으로 건너뛰지 말고 오류를 그대로 알린다.
   - 브랜치 이름: {타입}/#{번호}-{영문-소문자-하이픈}. 타입은 FEAT→feat, FIX→fix, CHORE→chore. 번호는 이슈를 만든 뒤 정해지니 초안에서는 #번호로 적는다.

## 2. 허락 받기
**이 스킬은 이슈와 브랜치만 만든다.** 사용자의 설명이 "고쳐줘", "추가해줘" 같은 작업 지시처럼 들려도 파일을 수정하거나 커밋하지 않는다. 그 내용을 이슈로 정리해 초안을 보여 주고 허락을 받은 뒤, 이슈와 브랜치를 만드는 것까지만 한다.
## 3. 생성 (허락 후)
1. 본문을 임시 파일에 쓰고 만든다.
   `gh issue create --repo 2m-2s/algomalgo-backend --title "<제목>" --body-file <파일> --label "<라벨>" --assignee @me`
2. 이슈 Type 지정: `gh api -X PATCH repos/2m-2s/algomalgo-backend/issues/<번호> -f type=<Task|Feature|Bug>` (실패하면 건너뛰고 알린다)
3. 프로젝트에 넣고 Status 를 지정한다 (아래 "프로젝트 필드 지정"). 이어서 Priority, Effort 를 지정한다 (아래 "Priority, Effort 지정").
4. 브랜치 만들기: 먼저 `git status` 로 커밋 안 한 변경이 없는지 확인한다. 변경이 있으면 브랜치는 만들지 않고 이유를 알린다. 깨끗하면 `gh issue develop <번호> --repo 2m-2s/algomalgo-backend --name "<브랜치명>" --base develop --checkout` 으로 develop 에서 브랜치를 만들어 이슈에 연결하고 그 브랜치로 이동한다.
5. 이슈 번호, URL, 만든 브랜치 이름을 알려 준다.

## 프로젝트 필드 지정
- 프로젝트 번호: `gh project list --owner 2m-2s --format json` 에서 제목이 `algomalgo_back` 인 것의 `number`.
- 프로젝트 ID: `gh project view <번호> --owner 2m-2s --format json` 의 `id`.
- 필드와 옵션 ID: `gh project field-list <번호> --owner 2m-2s --format json` 에서 이름(Status)과 옵션 이름으로 찾는다. (Priority, Effort 는 이 프로젝트의 필드가 아니다.)
- 이슈 추가(이미 있으면 기존 항목이 돌아온다): `gh project item-add <번호> --owner 2m-2s --url <이슈URL> --format json` 의 `id` 가 항목 ID.
- 값 지정: `gh project item-edit --id <항목ID> --project-id <프로젝트ID> --field-id <필드ID> --single-select-option-id <옵션ID>`
- 권한 오류가 나면 사람에게 `gh auth refresh -s project` 를 안내한다.

## Priority, Effort 지정 (Issue fields)
Priority, Effort 는 프로젝트 필드가 아니라 조직 `2m-2s` 의 Issue fields 라서 `gh project` 가 아니라 `gh api` 로 다룬다.
- 필드 ID와 옵션 이름 읽기: `gh api /orgs/2m-2s/issue-fields` 결과에서 `name` 이 Priority, Effort 인 항목의 `id` 와 `options[].name` 을 쓴다.
- 값 지정(기존 값을 지우지 않는 POST):
  `echo '{"issue_field_values":[{"field_id":<Priority ID>,"value":"<옵션 이름>"},{"field_id":<Effort ID>,"value":"<옵션 이름>"}]}' | gh api --method POST /repos/2m-2s/algomalgo-backend/issues/<번호>/issue-field-values --input -`
- 단일 선택 필드의 `value` 는 옵션 이름 문자열이고, 기존 옵션 이름과 정확히 같아야 한다.
- 권한 오류(403, 404)가 나면 건너뛰지 말고 오류를 그대로 알린다.

## Priority, Effort 기준
옵션 이름은 field-list 에서 읽은 것을 그대로 쓴다. 아래 기준에 가장 가까운 옵션을 고른다.
- Priority
   - 높음: 다른 작업을 막거나, 동작하지 않는 버그, 일정에 직접 영향이 있는 일
   - 중간: 이번 일정 안에 필요한 일반 기능과 설정
   - 낮음: 문서, 오타, 표기 통일, 정리처럼 급하지 않은 일
- Effort
   - 작음: 파일 1~2개, 1시간 안팎
   - 중간: 여러 파일, 반나절~하루
   - 큼: 여러 도메인에 걸치거나 며칠 이상
- 애매하면 한 단계 낮은 쪽을 고르고, 초안의 근거에 "애매함"이라고 적는다.
