---
name: open-pr
description: 현재 브랜치로 팀 컨벤션에 맞는 PR 초안을 만들고, 사람의 허락을 받은 뒤 develop 대상 PR을 생성한다
disable-model-invocation: true
---

저장소: `2m-2s/algomalgo-backend`. PR 머지, 리뷰 승인은 절대 하지 않는다 (사람이 한다).

## 1. 확인
1. 현재 브랜치명이 `{타입}/#{번호}-…` 형식인지 확인해 타입과 이슈 번호를 뽑는다. `develop`·`main` 이거나 형식이 다르면 멈추고 알린다.
2. `git status` 로 커밋 안 된 변경이 있으면 알린다.
3. `./gradlew build` 가 통과하는지 확인한다. 실패하면 고치고 다시 돌린다. DB가 꺼져서 실패한 것이면 사람에게 알린다.
4. `git log develop..HEAD` 와 `git diff develop...HEAD` 로 바뀐 내용을 본다. 커밋 메시지가 `{이모지} {타입}: #{번호} - 내용` 형식이 아니면 알린다.

## 2. 초안 만들기 (아직 푸시·생성하지 않는다)
- 제목: `{Type}/#{번호} {이슈이름}`. Type 은 브랜치 타입의 첫 글자만 대문자(`Feat`, `Fix`, `Chore`). 이슈이름은 `gh issue view <번호> --json title` 의 제목에서 `[TAG] ` 를 뗀 것.
- 본문: `.github/PULL_REQUEST_TEMPLATE.md` 를 읽어 칸을 채운다. 본문에 `closed #<번호>` 를 반드시 넣는다.
- 설정 값
  - Assignee: `@me`
  - Reviewer: 아래 `REVIEWERS` 에서 본인을 뺀 사람. `REVIEWERS = seongchan01, sujeongmoon, won3956, zxcfdsew`
  - Label: `gh label list` 에서 타입에 맞는 이름을 그대로 고른다. 없으면 건너뛰고 알린다.

## 3. 허락 받기
제목, 본문, 설정 값을 보여 주고 "푸시하고 PR을 만들까요?"라고 묻는다. **허락이 있기 전에는 `git push` 와 `gh pr create` 를 하지 않는다.**

## 4. 생성 (허락 후)
1. `git push -u origin HEAD` (작업 브랜치만. `develop`·`main` 푸시와 `--force` 금지)
2. `gh pr create --repo 2m-2s/algomalgo-backend --base develop --title "<제목>" --body-file <파일>`
3. `gh pr edit <PR번호> --add-assignee @me --add-reviewer <아이디,아이디> --add-label "<라벨>"`
4. PR URL 을 알려 주고, "팀원 전원 리뷰 후 마지막 리뷰어가 develop 에 머지"라고 상기시킨다.
