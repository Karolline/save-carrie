---
name: publish-task
description: 퍼블리셔. 개발자와 리뷰어가 끝낸 작업(개발자 보고와 리뷰 보고가 있는 것)을 main에 병합하고 plugin.json 버전과 git 태그를 맞춘다. 리뷰는 하지 않는다. 사용자가 /publish-task <이름>, 병합해줘, 릴리즈해줘라고 할 때 쓴다.
argument-hint: <지시서 이름>
---

# 병합과 릴리즈 (퍼블리셔)

새 대화에서 시작할 수 있어서 앞 단계의 대화는 모른다: 지시서, 개발자 보고, 리뷰 보고가 전부다. 리뷰어를 부르거나 개발자를 다시 띄우지 않는다 (`/run-task <이름>`이 한다). 사용자에게 (한국어로, 쉽게) 짧게 전한다.

## 1. 찾기

인자가 없으면 `git worktree list`의 `task/*` 브랜치를 보여 주고 고르게 한다. worktree의 `.claude/tasks/<이름>.report.md`(개발자 보고)를 읽고 한 일과 스스로 정한 것을 짧게 전한다. 보고가 없으면 도는 중이라고 알리고 끝낸다. 보고가 질문을 담고 있으면 `/run-task <이름>`으로 이어 가라고 하고 끝낸다.

## 2. 리뷰 보고 확인

`.review.md`가 없거나 "리뷰한 커밋" 뒤에 다른 파일을 바꾼 커밋이 있으면(`git diff --name-only <리뷰한 커밋> <브랜치>`) `/run-task <이름>`으로 리뷰부터 이어 가라고 하고 끝낸다. "합쳐도 됨"이고 "꼭 고칠 것"이 없으면 3단계. 아니면 남은 지적을 전하고 그래도 병합할지 묻는다.

## 3. 병합

main을 바꾸므로 먼저 묻는다. OK면:

1. 저장소 맨 위에서 `git merge --ff-only task/<이름>`. 안 되면 worktree에서 rebase한다.
2. 지시서와 보고서(`.claude/tasks/<이름>.md`, `.report.md`, `.review.md`)를 지우는 커밋을 만든다.
3. worktree와 로컬 브랜치를 지운다: `git worktree remove .claude/worktrees/<이름>`, `git branch -d task/<이름>`. 원격에 올라가 있던 작업 브랜치는 사용자가 지운다.

## 4. 릴리즈

지시서의 "릴리즈" 절 버전으로: `plugins/save-carrie/.claude-plugin/plugin.json`의 `version`을 올리고, 필요하면 README를 맞추고, `claude plugin validate .`와 `claude plugin validate plugins/save-carrie`를 돌려 통과를 확인하고, `Release vX.Y.Z` 커밋을 만들고 태그 `vX.Y.Z`를 붙인다. 사용자에게 버전과 이유를 한국어 한 줄로 알린다 (semver를 자주 잊는다).

push, 태그 push, GitHub 릴리즈는 사용자가 한다. 요청이 없으면 `git push`와 `git push origin vX.Y.Z`를 알려 준다.
