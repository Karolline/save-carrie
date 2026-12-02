# AGENTS.md

이 저장소에서 일하는 코딩 에이전트를 위한 안내. (개발용이다. 사용자에게 설치되지 않는다.)

## 프로젝트

SaveCarrie(저장소 `save-carrie`): 취업 준비생이 채용공고를 주면 공고 해부, 회사 동향, (이력서가 있으면) 나와의 핏을 담은 HTML 리포트를 만들어 주는 **Claude Code 플러그인**. 웹앱·서버·DB·로그인이 없다. 목표는 누구나 두 줄로 설치해 쓰고 star를 받는 것이다.

## 구조

- `plugins/save-carrie/`: **사용자에게 설치되는 것은 이 폴더뿐이다.** `.claude-plugin/plugin.json`(이름, 버전, 설명)과 `skills/analyze-job/`(`SKILL.md` 절차와 절대 규칙, `analysis-rules.md` 분석 기준, `report-template.html`·`index-template.html` 틀, `strings.md` 한/영 화면 글).
- `.claude-plugin/marketplace.json`: 마켓플레이스. 플러그인 source는 `./plugins/save-carrie`.
- `examples/`: 가상 회사의 샘플 리포트와 목록. `docs/images/`: README 스크린샷.
- GitHub Pages(main 맨 위 폴더): `https://karolline.github.io/save-carrie/examples/`에서 샘플을 보여 준다. `.nojekyll`은 Jekyll이 `{{…}}` 자리 표시를 건드리지 않게 끄고, 맨 위 `index.html`은 `examples/`로 넘긴다. README의 샘플 링크가 이 주소를 쓰므로 샘플 파일 이름을 바꾸면 README 링크도 고친다.
- `README.md`(한국어, 메인), `README.en.md`, `LICENSE`(MIT).
- `.claude/`, `AGENTS.md`, `CLAUDE.md`: 개발용. `plugins/save-carrie/` 밖에 있어서 설치되지 않는다. 이 개발용 파일을 `plugins/save-carrie/` 안에 두지 않는다.

## 절대 규칙

- **공개 저장소다.** 사용자의 실제 지원 기록, 이력서, 실제 회사 이름이 든 실제 분석을 커밋하지 않는다. 예시는 가상 회사(출처 링크는 `example.com`)로, "예시 데이터" 띠를 붙인다. 직접 돌려 본 결과는 `save-carrie/`(`.gitignore`)에 남는다.
- **런타임 의존성이 없다.** Python·Node 같은 프로그램을 실행에 요구하지 않는다 (일반 사용자 PC에 없다). 외부 라이브러리·CDN을 쓰지 않는다. 플러그인이 쓰는 것은 Claude Code 도구(파일 읽기·쓰기, 웹 검색·가져오기, 브라우저 열기 명령)뿐이다.
- **리포트는 HTML 파일 하나로 완결한다.** CSS를 안에 넣고 외부 폰트·스크립트·CDN·`@import`가 없다 (출처 링크 `<a>`는 된다). 디자인은 템플릿에 고정하고 Claude는 내용만 채운다.
- `SKILL.md`의 절대 규칙(이력서·공고에 없는 것을 만들지 않음, 회사 동향은 웹 검색 출처 필수, 핏 상/중/하)을 약하게 줄이지 않는다.
- 새 의존성이나 서버·DB를 넣지 않는다. 필요해 보이면 먼저 묻는다.
- 문서(`README.md`, `AGENTS.md`, `.claude/`)와 주석은 한국어, `README.en.md`만 영어. 식별자와 파일 이름은 영어. 커밋 메시지는 한국어, 끝줄 `Co-Authored-By: ...`은 그대로.

## 확인하는 법 (사람이 다시 할 때)

1. 형식: `claude plugin validate .` (마켓플레이스)와 `claude plugin validate plugins/save-carrie` (플러그인). 둘 다 `Validation passed`.
2. 로컬 설치: `claude plugin marketplace add <저장소 경로>` 뒤 `claude plugin install save-carrie@save-carrie`, `claude plugin details save-carrie`에 스킬 `analyze-job`이 보인다. 고친 뒤에는 `/reload-plugins`나 새 세션. 설치 없이 보려면 `claude --plugin-dir plugins/save-carrie`.
3. 빈 임시 폴더에서 Claude Code를 열고 가상 공고로 다음을 본다:
   1. 첫 실행에서 언어·이력서를 묻고 `save-carrie/settings.md`를 쓴다.
   2. 이력서 있음 + 붙여 넣은 공고: 맨 위 핏 요약(배지·결론·도넛 3개·비는 곳·확인 필요)과 탭 4개, 차트 개수와 판정 칩 수가 같고, 근거마다 이력서 인용, 회사 동향 사실마다 출처.
   3. 이력서 없음: 지원 조건·요구사항 판정·핏 요약(배지·차트·비는 곳)이 없고 "이런 경험이 있다면 강조하세요"가 나온다.
   4. 영어 설정: 리포트와 목록이 영어.
   5. 실패하는 URL: 지어내지 않고 붙여넣기·캡처를 부탁한다.
   6. 리포트 둘 이상: `index.html`에 모두 나오고 분석일 최신순, 열 머리를 누르면 정렬.
   7. 리포트에 `<link>`·`<script src>`·`@import`·웹 폰트가 없다 (`grep -nE "<link|<script src|@import" save-carrie/reports/*.html`).
   회사 동향 조사는 실제 공개 공고 하나로 출처가 붙는지만 보고, 그 결과는 커밋하지 않는다.
4. `examples/`의 샘플을 브라우저로 열어 본다. 템플릿의 CSS나 구조를 바꾸면 샘플과 `docs/images/`의 스크린샷도 다시 만든다.

## 버전

`plugins/save-carrie/.claude-plugin/plugin.json`의 `version`과 git 태그 `vX.Y.Z`를 맞춘다 (`MAJOR.MINOR.PATCH`). 릴리즈 때만 올린다. 사용자가 출시를 부탁할 때만.

## push

push(브랜치, 태그)와 GitHub 저장소 만들기는 사용자만 한다. 에이전트는 로컬 커밋까지만 한다. 커밋은 작게.

## 작업 흐름 (Claude Code)

기획자 → 개발자 → 리뷰어 → 퍼블리셔 순서이고, 단계 사이는 `.claude/tasks/`의 파일(지시서 `<이름>.md`, 개발자 보고 `<이름>.report.md`, 리뷰 보고 `<이름>.review.md`)로 넘긴다. 작업 브랜치는 `task/<이름>`, worktree는 `.claude/worktrees/<이름>`.

- `.claude/skills/plan-task`: `/plan-task <만들 것>`. 사용자와 기획하고 지시서를 작업 브랜치에 커밋한다.
- `.claude/skills/run-task`: `/run-task <만들 것 | 이름>`. 기획자, 개발자, 리뷰어를 차례로 부른다.
- `.claude/agents/developer.md`, `reviewer.md`: 구현과 리뷰.
- `.claude/skills/publish-task`: `/publish-task <이름>`. main에 병합하고 `plugin.json` 버전과 태그를 맞춘다.
