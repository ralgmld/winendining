# 와인앤다이닝 웹사이트

대학생 연합 와인동아리 와인앤다이닝(@winendining) 소개 사이트입니다.
사이트 전체가 `index.html` 파일 하나에 들어 있습니다.

## 수정하는 법

1. 저장소에서 `index.html`을 누르고 오른쪽 위 연필(Edit) 아이콘을 누릅니다.
2. 내용을 고친 뒤 **Commit changes**를 누릅니다.
3. 1~2분 뒤 사이트에 반영됩니다.

자주 고치는 곳 (편집 화면에서 Ctrl+F로 찾기):

| 바꿀 내용 | 찾을 글자 |
|---|---|
| 하반기 활동 일정 | `2026 하반기 활동` |
| 모집 일정 · 입회비 | `11.5기 모집`, `입회비` |
| 와인 목록 | `const W=[` |
| 동아리에서 마신 와인 | `const EV=` |
| 취향 테스트 질문 | `const Q=[` |
| 인스타그램 링크 | `instagram.com/winendining` |

## 활동 사진 넣는 법

1. 저장소에 `images` 폴더를 만들고 사진을 올립니다 (예: `images/mt.jpg`).
2. `index.html`에서 `사진 준비 중` 칸을 `<img src="images/mt.jpg" alt="와당 MT">`로 바꿉니다.

## 배포 설정

- Settings → Pages → Source: **Deploy from a branch**, Branch: **main / (root)**
- 도메인 연결: Settings → Pages → Custom domain
