---
name: create-issue
description: 요청 내용을 팀 이슈 템플릿(Feat/Fix/Chore)에 맞춰 이슈 초안으로 만들고, 사람의 허락을 받은 뒤 GitHub 이슈를 생성한다
disable-model-invocation: true
argument-hint: "[만들 이슈에 대한 설명]"
---

저장소: `2m-2s/algomalgo_back`, 프로젝트: `algomalgo_back`. 인자(`$ARGUMENTS`)가 이슈로 만들 작업 설명이다.

**이 스킬은 이슈만 만든다.** 
사용자의 설명이 "고쳐줘", "추가해줘" 같은 작업 지시처럼 들려도 파일을 수정하거나 커밋하지 않는다. 
그 내용을 이슈로 정리해 초안을 보여 주고 허락을 받는 것까지만 한다. 
실제 작업은 이슈가 만들어진 뒤 `/start-issue` 로 시작한다.

## 1. 초안 만들기 (아직 아무것도 생성하지 않는다)
1. 작업 성격으로 타입을 정한다. 새 기능 `FEAT`, 버그·오류 수정 `FIX`, 빌드·설정·유지보수 `CHORE`. 애매하면 사람에게 묻는다.
2. `.github/ISSUE_TEMPLATE/` 에서 해당 타입 템플릿 파일을 읽는다. front matter(`---` 사이)는 빼고 본문 구조를 그대로 쓴다. 칸을 채울 수 없으면 비워 두지 말고 사람에게 묻는다.
3. 제목은 `[FEAT] 이슈이름` 형식이다. 이슈이름은 한국어로 짧게.
4. 아래 값을 정해 둔다.
   - Assignee: 본인(`@me`)
   - Label: `gh label list` 에서 타입에 맞는 이름을 그대로 고른다. 없으면 건너뛰고 알린다.
   - Type(이슈 타입): chore → Task, feat → Feature, fix → Bug (조직에 없는 이름이면 건너뛰고 알린다)
   - Priority, Effort: 추측하지 말고 사람에게 묻는다. 선택지는 아래 "프로젝트 필드 지정"의 field-list 로 읽어서 보여 준다.
## 2. 허락 받기
제목, 본문 전체, Label, Assignee, Type, Priority, Effort를 한 번에 보여 주고 "이대로 만들까요?"라고 묻는다. **허락이 있기 전에는 `gh issue create` 를 실행하지 않는다.** 수정 요청이 오면 고쳐서 다시 보여 준다.

## 3. 생성 (허락 후)
1. 본문을 임시 파일에 쓰고 만든다.
   `gh issue create --repo 2m-2s/algomalgo_back --title "<제목>" --body-file <파일> --label "<라벨>" --assignee @me`
2. 이슈 Type 지정: `gh api -X PATCH repos/2m-2s/algomalgo_back/issues/<번호> -f type=<Task|Feature|Bug>` (실패하면 건너뛰고 알린다)
3. 프로젝트에 넣고 값 지정 (아래 "프로젝트 필드 지정" 참고).
4. 이슈 번호와 URL을 알려 준다. 브랜치는 만들지 않는다 (`/start-issue` 가 한다).

## 프로젝트 필드 지정
- 프로젝트 번호: `gh project list --owner 2m-2s --format json` 에서 제목이 `algomalgo_back` 인 것의 `number`.
- 프로젝트 ID: `gh project view <번호> --owner 2m-2s --format json` 의 `id`.
- 필드와 옵션 ID: `gh project field-list <번호> --owner 2m-2s --format json` 에서 이름(Status, Priority, Effort)과 옵션 이름으로 찾는다.
- 이슈 추가(이미 있으면 기존 항목이 돌아온다): `gh project item-add <번호> --owner 2m-2s --url <이슈URL> --format json` 의 `id` 가 항목 ID.
- 값 지정: `gh project item-edit --id <항목ID> --project-id <프로젝트ID> --field-id <필드ID> --single-select-option-id <옵션ID>`
- 권한 오류가 나면 사람에게 `gh auth refresh -s project` 를 안내한다.
