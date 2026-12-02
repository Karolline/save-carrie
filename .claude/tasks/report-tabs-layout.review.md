리뷰한 커밋: f2f87d0

## 리뷰 결과: 합쳐도 됨

(리뷰 뒤 고침 커밋 812dcff, 59f540c, f2f87d0을 다시 리뷰한 결과. 첫 리뷰는 아래 "첫 리뷰" 절에 남긴다.)

### 꼭 고칠 것
없음.

### 고치면 좋은 것
- 참고: 812dcff는 7줄을 고쳤다고 했지만 `<`의 백슬래시가 빠진 채 커밋됐고, 59f540c에서 바로잡았다. 지금 결과는 맞으므로 고칠 것은 없다.

### 확인한 것
- **1. `.chip.mismatch` 복원** (`plugins/save-carrie/skills/analyze-job/report-template.html:103`, `:108`): 선택자를 `.chip.none,.chip.mismatch`로 묶어 `.chip.none`과 같은 배경(#fcdbe2), 글자색(#a3304a), `::before` ✕(`\2715`)를 쓴다. main의 정의와 같은 방식이다. 지원 조건 칩 안내(`report-template.html:268`)와 `strings.md:54`의 `st_mismatch`도 그대로다.
- **2. 메타 JSON 안내** (`report-template.html:7`): 백슬래시를 포함한 `<`가 글자 그대로 있다. main의 7줄과 글자까지 같고, `SKILL.md:76`과 맞는다.
- **3. README 첫 문장** (`README.md:52`, `README.en.md:49`): "항상"/"always"는 회사·직무·마감일에만 걸린다. 핏 요약 앞에 "(이력서가 있으면)"/"(with a résumé)"이 붙었다.
- **4. gaps 안내** (`report-template.html:222`): "둘 다 없으면 gaps째 지우고, 한쪽만 있으면 그 상자만 두고 gaps에 class "single"을 더한다"가 들어갔다. `.gaps.single` CSS(`:128`)가 있다.
- **새 문제 없음**: 7da31cb 이후 플러그인에서 바뀐 것은 `report-template.html`의 세 곳(7, 103/108, 222줄)뿐이다. 나머지는 README 두 줄과 `.claude/tasks/` 파일이다. `examples/`와 `docs/images/`는 바뀌지 않았다.
- **앞선 통과 항목 유지**: 템플릿 둘과 `examples/*.html`에서 `<link|<script src|@import|@font-face|url(` grep 결과 없음. `{{s:…}}` 키가 모두 `strings.md`에 있다. `save-carrie-meta` 스크립트 줄은 그대로다.
- **규칙**: 새 커밋은 작고 메시지는 한국어, 끝줄 `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. push, 버전 변경, GitHub 작업 없음.
- **검증**: `claude plugin validate .`와 `claude plugin validate plugins/save-carrie` 둘 다 `Validation passed`.

---

# 첫 리뷰

리뷰한 커밋: 7da31cb

## 리뷰 결과: 고친 뒤 합치기

`task/report-tabs-layout`(커밋 4개와 지시서 커밋)를 지시서의 끝났다고 보는 조건 1~10, 하지 않을 것, AGENTS.md 절대 규칙에 비춰 봤다. 구조, 이력서 없음 분기, strings 키, 절대 규칙 5, 샘플 도넛 개수, 인쇄 CSS, 메타 JSON, 외부 리소스는 모두 문제없다. 템플릿에서 시안으로 옮길 때 기존 내용 두 곳이 빠졌고, 그 둘만 고치면 된다.

### 꼭 고칠 것

- [plugins/save-carrie/skills/analyze-job/report-template.html:100-109] `.chip.mismatch` 스타일이 없어졌다.
  - main 템플릿에는 `.chip.none,.chip.mismatch{...}`와 `.chip.none::before,.chip.mismatch::before{content:"\2715"}`가 있었다. 새 템플릿에는 ok, partial, none, check 네 가지만 남았다.
  - 그런데 같은 파일 268줄의 안내는 지원 조건 칩으로 `mismatch(안 맞음)`을 쓰라고 하고, `strings.md:54`에도 `st_mismatch`가 그대로 있다.
  - 그래서 지원 조건이 `안 맞음`이면 칩이 배경색도 ✕ 표시도 없는 맨 글자로 나온다. `안 맞음`은 기술 핏이 `상`이어도 반드시 눈에 띄어야 하는 신호다(analysis-rules.md:44).
  - 시안에 이 클래스가 없어서 그대로 옮겨진 것으로 보인다. 고치는 법: `.chip.mismatch`를 `.chip.none`과 같은 배경, 글자색, `::before` ✕로 되살린다. 샘플은 `mismatch`를 쓰지 않으니 같이 고칠 필요가 없다.
- [plugins/save-carrie/skills/analyze-job/report-template.html:7] 메타 JSON 안내의 `<`가 `<`로 깨졌다.
  - main에서는 "JSON 규칙(`<`는 <)을 따른다"였다. 지금은 "(`<`는 <)"이라 "`<`는 그대로 둔다"로 읽힌다.
  - `SKILL.md:76`은 여전히 "`<`는 `<`로 쓴다"여서 두 지시가 서로 어긋난다.
  - 템플릿 말을 따르면 회사 이름이나 직무에 `</script>`가 들어갔을 때 메타 스크립트가 일찍 닫힌다. 그러면 목록이 그 리포트를 읽지 못한다.
  - 메타 JSON 자체(387줄)는 main과 같다. 바뀐 것은 이 안내 글뿐이다. main의 글로 되돌린다.

### 고치면 좋은 것

- [README.md:52], [README.en.md:49] 첫 문장이 핏 요약이 "항상 보여요" / "The top always shows ... a fit summary"라고 한다. 바로 아래 문단은 이력서가 없으면 배지·차트·비는 곳이 빠진다고 한다. "항상"을 회사·직무·마감일에만 걸고, 핏 요약 앞에는 "(이력서가 있으면)"을 붙이면 어긋나지 않는다.
- [plugins/save-carrie/skills/analyze-job/report-template.html:222] 핏 요약의 gaps 상자 안내가 한 경우만 다룬다. "확인할 것이 없으면" 무엇을 할지는 적혀 있지만, 비는 곳이 없는 경우(모두 충족)와 둘 다 없는 경우는 적혀 있지 않다. 이렇게 한 줄 더하면 된다: "둘 다 없으면 gaps째 지우고, 한쪽만 있으면 그 상자만 두고 `single`".
- 커밋 끝줄(e4d3842 다음 커밋 4개)이 `Co-Authored-By: Claude Sonnet 5.5`이다. AGENTS.md는 "끝줄 `Co-Authored-By: ...`은 그대로"라고만 하고, 개발자는 자기 세션의 시스템 안내를 따랐다고 보고했다. 규칙을 어긴 것은 아니다. 모델 이름을 Opus 5.5로 통일하려면 퍼블리셔나 사용자가 정할 일이고, 이 때문에 히스토리를 다시 쓸 필요는 없다고 본다.

### 확인한 것

- **형식 검사**: `claude plugin validate .`와 `claude plugin validate plugins/save-carrie` 둘 다 `✔ Validation passed` (조건 1). `plugins/save-carrie/` 안에는 `.claude-plugin`, `skills`뿐이다.
- **외부 리소스**: `grep -nE "<link|<script src|@import|url\("`를 템플릿 둘, `examples/*.html`, 시안에 돌렸고 결과가 없다 (조건 2). 샘플의 `http` 링크는 `example.com`과 `github.com/&lt;owner&gt;` 바닥글뿐이다. `<owner>`는 바뀌지 않았다.
- **strings 키 (조건 7)**
  - 두 템플릿의 `{{s:…}}` 키를 모두 `strings.md`와 대조했다. 빠진 키가 없다. 검색에 걸린 `auto`, `none` 등은 CSS 값을 잘못 잡은 것이다.
  - `basis`와 `h_fit`은 `plugins/`, `examples/`, README, AGENTS.md 어디에서도 쓰이지 않는다.
  - 새 키 `tab_fit`, `tab_posting`, `tab_interview`, `q_hint`와 바뀐 `fit_label`이 한/영 모두 있다.
- **이력서 없음 분기 (조건 6)**: 템플릿 12, 203, 234-242, 251, 260, 264, 280, 342, 350줄의 `TEMPLATE: IF`와 주석에 다음이 다 드러난다.
  - 첫 탭 이름 `tab_posting` (panel-title 포함)
  - 핏 요약 세 블록을 빼고 결론을 `solo`로
  - 확인 필요 상자를 `gaps single`로 전체 폭
  - 지원 조건 빼기
  - 칩 대신 `req nochip`과 쉬운 말 풀이
  - 어필 인용 빼기

  SKILL.md:68과 README 두 개도 같은 내용이다.
- **절대 규칙 5**: SKILL.md:20은 상/중/하 세 단계와 "`85% 매칭` 같은 가짜 정밀도를 쓰지 않는다"를 그대로 두었다. 근거 문구만 "핏 요약 차트에 그룹별 충족·부분·없음 개수"로 바뀌었다. analysis-rules.md:44는 `안 맞음`을 "한 줄 결론과 비는 곳에"로 고쳤고 "지원 여부는 사용자가 정한다"는 남아 있다. 약해지지 않았다. 규칙 1~4와 6은 바뀌지 않았다.
- **샘플 도넛 개수와 칩 수 (조건 3 일부)**: 묶음마다 맞다.

  | 묶음 | 도넛 | 판정 칩 |
  |---|---|---|
  | 주요업무 | 1/2 | 충족 1, 부분 1 |
  | 자격요건 | 2/4 | 충족 2, 부분 1, 없음 1 |
  | 우대사항 | 1/2 | 충족 1, 없음 1 |

  예전 샘플의 "자격요건 4개 중 2개 충족, 1개 부분, 1개 없음"과도 같다. 범례에서 0인 항목은 빠져 있다.
- **샘플 내용**: 예전 샘플과 본문 텍스트를 줄 단위로 비교했다. 인용, 출처, 문장은 모두 남아 있다. 바뀐 것은 다음뿐이다.
  - 구조와 라벨 (`판정 근거`, `근거`, `내가 기여할 것` 라벨이 빠짐)
  - 행간 읽기의 근거 인용을 같은 줄로 합침

  회사 동향 카드 순서는 지시서 표와 같다 (기본 사항, 돈, 경쟁사, 사용자, 방향). 샘플에 `TEMPLATE`와 `{{`가 남지 않았다 (조건 10). 예시 띠가 있다.
- **인쇄 CSS (조건 4는 코드로만 확인)**: 템플릿 174-183줄을 봤다.
  - `.tabs{display:none}`
  - `.panel{display:block!important}`
  - `.panel-title{display:block}`
  - `details>*{display:block}`
  - `beforeprint` 스크립트 유지 (390줄)

  각 패널에는 탭 이름과 같은 `h2.panel-title`이 있다. 인쇄 미리보기를 눈으로 본 사람은 아직 없다. 개발자도 보지 못했다고 보고했다.
- **메타 JSON (조건 8)**: `save-carrie-meta` 스크립트 줄은 main과 글자까지 같다. 샘플 메타도 같은 형식이다.
- **목록**: `index-template.html`과 `examples/index.html`에서는 `.badge.high/mid/low`의 색 세 줄만 칩과 같은 파스텔 값으로 바뀌었다. 표 구조와 정렬 스크립트는 그대로다.
- **탭과 반응형**: 탭은 라디오 `:checked ~` 선택자로만 동작하고 새 스크립트가 없다. 포커스 테두리(96줄), 최대 폭 1040px, 720px 이하에서 1열(166-173줄)도 있다.
- **문서와 언어**: README.md와 AGENTS.md는 한국어, README.en.md는 영어다. 식별자는 영어다. AGENTS.md 시험 항목 2, 3이 새 구조에 맞게 고쳐졌다.
- **공개 저장소**: 샘플은 가상 회사 ACME 푸드테크와 `example.com` 출처만 쓴다. 개발자의 시험 실행 결과(가상 공고 ZETA 모빌리티)는 커밋되지 않았다.
- **하지 않을 것**: 버전 변경, push, GitHub 작업이 없다. 분석 규칙은 판정 근거 표시 방식만 바뀌었다.
- **눈으로 보지 않은 것**: 브라우저, 400px 폭, 시험 실행(조건 3, 5, 9)은 리뷰어가 다시 돌리지 않았다. 개발자 보고만 근거로 한다.
