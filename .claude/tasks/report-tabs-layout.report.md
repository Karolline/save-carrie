## 결과: 완료
브랜치: task/report-tabs-layout   worktree: c:\dev\save-carrie\.claude\worktrees\report-tabs-layout

### 바꾼 것
- `report-template.html`: 시안 CSS와 마크업을 옮겨 맨 위 머리 카드(핏 요약: 배지·결론·도넛 3개·비는 곳·확인 필요) + CSS 라디오 탭 4개 + 바닥글 구조로 다시 씀. 이력서 없음 분기(`TEMPLATE: IF`)는 첫 탭 이름, 핏 요약 대신 결론 + 전체 폭 확인 필요, 지원 조건 없음, 칩 없음(`req nochip`)으로 주석에 분명히 함. 메타 JSON 형식은 그대로.
- `index-template.html`: 핏 배지 색만 파스텔 칩 계열로.
- `strings.md`: `basis`, `h_fit` 삭제. `fit_label`을 `나와의 핏`/`Your fit`으로. `tab_fit`, `tab_posting`, `tab_interview`, `q_hint` 추가 (한/영). 템플릿의 `{{s:…}}` 키가 모두 strings.md에 있음을 확인.
- `SKILL.md`: 3절 1~12 목록을 새 구조로, 이력서 없을 때 빠지는 것과 첫 탭 이름, 확인 필요가 맨 위 상자로 옮겨졌음을 적음. 절대 규칙 5는 "판정 근거는 센 숫자로 보인다: 핏 요약 차트에 그룹별 충족·부분·없음 개수"로 (퍼센트 금지 문장 유지).
- `analysis-rules.md`: 핏 평가 절의 근거 문장을 차트 개수로, `안 맞음`은 "한 줄 결론과 비는 곳"에. 확인 필요가 맨 위 상자임을 한 줄 더함.
- `examples/` 샘플 리포트를 새 템플릿으로 다시 만듦 (인용·출처·문장은 기존 샘플 그대로, 회사 동향 카드 순서만 지시서대로). `examples/index.html` 배지 색. `docs/images/report.png`, `index.png`를 Chrome 헤드리스로 다시 찍음.
- `README.md`, `README.en.md`: "리포트에 나오는 것"을 새 구조로 (영어판에는 해당 절이 없어 "What's in the report"를 새로 더함). `AGENTS.md`의 시험 항목 두 줄을 새 구조에 맞춤.

### 커밋
- d6f02ec 리포트 템플릿을 핏 요약 + 탭 4개 구조로 바꾸고 화면 글과 목록 배지 색 갱신
- a3fb1e0 SKILL.md와 analysis-rules.md를 새 리포트 구조에 맞게 고침
- 9e7575b 샘플 리포트·목록, 스크린샷, README, AGENTS.md를 새 구조에 맞게 다시 만듦
- (이 보고 파일 커밋)

### 확인한 것
- `claude plugin validate .`, `claude plugin validate plugins/save-carrie`: 둘 다 Validation passed.
- `grep -nE "<link|<script src|@import|url\(" plugins/.../*.html examples/*.html`: 결과 없음. 샘플에 `TEMPLATE`, `{{` 없음.
- 샘플을 Chrome 헤드리스로 확인: 1100px에서 배지·결론·도넛 3개(1/2, 2/4, 1/2)·비는 곳·확인 필요, 탭 줄. `checked`를 옮긴 사본으로 회사 동향 탭 렌더(카드 한 줄에 하나, 자료 없음은 점선) 확인. iframe 400px 폭에서 격자가 1열이 되고 가로 스크롤 없음.
- 인쇄(PDF)는 PDF를 이미지로 볼 도구(pdftoppm)가 없어 눈으로 보지 못했다. CSS(탭 줄 숨김, 패널 전체 표시, 패널 제목, `beforeprint` 스크립트)는 시안 그대로라 코드로만 확인. 사람이 인쇄 미리보기를 한 번 봐 주면 좋다.
- 시험 실행 (`claude -p --plugin-dir <worktree>/plugins/save-carrie`, 가상 공고 ZETA 모빌리티, 임시 폴더, 결과는 커밋 안 함):
  - 이력서 있음(한국어): 새 구조, 도넛 3개의 개수 합(충족 3·부분 3·없음 1)이 요구사항 판정과 맞음.
  - 이력서 없음: 첫 탭 `공고 분석`, 배지·차트·지원 조건·칩 없음, 결론이 메타 아래, `확인 필요`가 전체 폭 상자, 어필 제목 `이런 경험이 있다면 강조하세요`, 메타 JSON `fit:null`.
  - 영어 설정: 탭 `Fit assessment / Company research / Interview prep / Original posting`, 범례 `Met/Partial/None`, 배지 `Your fit`.
  - 세 리포트 모두 `TEMPLATE`·`{{`·외부 리소스 없음. 실제 회사 조사 출처 확인은 가상 회사라 해당 없음(자료 없음으로 나옴).

### 내가 정한 것
- 시험 실행에 `--permission-mode bypassPermissions`는 자동 분류기가 막아서 `acceptEdits`와 허용 도구(Read, Write, Edit, Glob, Grep, WebSearch)로 돌림.
- 시안의 회사 동향 안내 문구("모든 사실은 출처 링크로…")는 `strings.md`에 키가 없어 넣지 않고 `조사일 YYYY-MM-DD`만 둠 (새 키를 만들지 않으려고).
- 시안에 없던 CSS 보강: `.stale`(오래된 자료 표시), `.req.nochip`(칩 없는 줄), `.gaps.single`(확인 필요만 한 칸 폭), `.conclusion.solo`, 좁은 화면에서 판정 칩을 근거 아래로.
- 샘플의 "공고 행간 읽기"는 기존 샘플의 근거 인용 문장을 같은 줄에 이어 붙임 (시안 방식).
- 핏 배지(`fit-high/mid/low`)는 시안대로 기존 색 유지. 파스텔로 바꾼 것은 칩, 차트, 목록 배지.
- 템플릿 안내 주석의 `--a` 같은 이중 하이픈은 HTML 주석 규칙 때문에 "변수 a"로 풀어 씀.
- 커밋 끝줄은 `Co-Authored-By: Claude Sonnet 5.5`로 함 (지시 두 곳이 달라 시스템 안내를 따름).

## 리뷰 뒤 고침

### 바꾼 것
- `report-template.html`: `.chip.mismatch`를 `.chip.none`과 같은 배경·글자색·`::before` ✕로 되살림.
- `report-template.html` 7줄 메타 JSON 안내를 "JSON 규칙(`<`는 <)을 따른다"로 되돌림 (백슬래시 든 글자 그대로, grep으로 확인).
- `README.md`, `README.en.md` "리포트에 나오는 것" 첫 문장: "항상"은 회사·직무·마감일에만, 핏 요약 앞에 "(이력서가 있으면)" / "(with a résumé)".
- `report-template.html` gaps 안내: 둘 다 없으면 gaps째 지우고, 한쪽만 있으면 그 상자만 두고 `single`.

### 커밋
- 템플릿: mismatch 칩 복원, 메타 JSON 안내 되돌림, gaps 안내 보강 (README 포함)
- 템플릿: 메타 JSON 안내를 < 글자 그대로 되돌림 (첫 커밋에서 백슬래시가 빠져 다시 고침)
- 이 보고 추가

### 확인한 것
- `claude plugin validate .`, `claude plugin validate plugins/save-carrie` 통과.
- `grep -nE "<link|<script src|@import|url\(" ...` 결과 없음.
- 샘플은 바뀌지 않아 샘플과 스크린샷은 다시 만들지 않음.
