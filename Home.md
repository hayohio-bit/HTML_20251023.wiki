# HTML & CSS 학습 위키

이 위키는 HTML 과 CSS 를 처음 배우는 사람이 순서대로 읽어 나갈 수 있도록 주제별로 정리한 학습 자료입니다. 각 페이지는 개념 설명, 속성 표, 실행 가능한 코드 예시, 자주 하는 실수, 연습 과제로 구성되어 있습니다.

## 이 위키를 읽는 방법

처음 배우는 경우에는 1번 페이지부터 순서대로 읽으시기 바랍니다. 이미 기초를 아는 경우에는 아래 목차에서 필요한 주제만 골라 읽어도 됩니다. 각 페이지 하단에는 관련된 다른 페이지로 이동하는 링크가 있습니다.

코드 예시는 대부분 그대로 복사해서 `.html` 파일로 저장하면 브라우저에서 바로 실행됩니다. 눈으로 읽고 넘어가지 말고 직접 실행해서 값을 바꿔 보시기 바랍니다. 값을 바꿨을 때 화면이 어떻게 달라지는지 확인하는 과정이 개념을 이해하는 가장 빠른 방법입니다.

## 목차

### 1부. HTML

HTML(HyperText Markup Language)은 웹 페이지의 구조와 의미를 나타내는 마크업 언어입니다. 무엇이 제목이고 무엇이 목록이며 무엇이 입력 양식인지를 브라우저와 검색 엔진에 알려 주는 역할을 합니다.

| 페이지 | 다루는 내용 |
| --- | --- |
| [01. HTML 기초와 문서 구조](01-HTML-Basics) | 태그·요소·속성의 정의, DOCTYPE, head 와 body, 메타 태그 |
| [02. 텍스트 관련 태그](02-HTML-Text-Tags) | 제목, 단락, 강조, 인용, 서식 있는 텍스트 |
| [03. 목록과 표](03-HTML-Lists-and-Tables) | ul, ol, dl, table 의 전체 구조와 셀 병합 |
| [04. 이미지와 링크](04-HTML-Images-and-Links) | img, picture, figure, a 태그와 경로 지정 |
| [05. 폼(입력 양식)](05-HTML-Forms) | form, input 의 모든 type, 선택 요소, 입력 검증 |
| [06. 시맨틱 구조](06-HTML-Semantic-Structure) | header, nav, main, section, article, aside, footer |
| [07. 멀티미디어와 임베드](07-HTML-Media-and-Embed) | audio, video, iframe, svg, canvas |
| [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility) | id, class, data-*, ARIA, 키보드 접근성 |

### 2부. CSS 기초

CSS(Cascading Style Sheets)는 HTML 로 만든 구조에 시각적 표현을 입히는 언어입니다. 색상, 크기, 여백, 배치, 애니메이션을 모두 CSS 가 담당합니다.

| 페이지 | 다루는 내용 |
| --- | --- |
| [09. CSS 적용 방법과 기본 문법](09-CSS-Basics) | 인라인·임베디드·외부 파일, 선언 블록의 구조 |
| [10. 선택자](10-CSS-Selectors) | 기본 선택자, 결합자, 속성 선택자, 의사 클래스, 의사 요소 |
| [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity) | 명시도 계산법, 캐스케이드, 상속, !important |
| [12. 단위와 색상](12-CSS-Units-and-Colors) | px, em, rem, %, vw, vh, 색상 표기법, calc, clamp |

### 3부. 시각 표현

| 페이지 | 다루는 내용 |
| --- | --- |
| [13. 박스 모델](13-CSS-Box-Model) | content, padding, border, margin, box-sizing, 마진 상쇄 |
| [14. 텍스트와 폰트](14-CSS-Text-and-Fonts) | 글꼴 지정, 줄 간격, 정렬, 웹폰트, 줄바꿈 제어 |
| [15. 배경, 테두리, 그림자](15-CSS-Backgrounds-and-Borders) | background 계열 속성, 그라디언트, border-radius, box-shadow |

### 4부. 레이아웃

| 페이지 | 다루는 내용 |
| --- | --- |
| [16. display 와 요소의 흐름](16-CSS-Display-and-Flow) | block, inline, inline-block, none, visibility |
| [17. position 과 쌓임 맥락](17-CSS-Position-and-Z-Index) | static, relative, absolute, fixed, sticky, z-index |
| [18. float 와 clear](18-CSS-Float-and-Clear) | float 의 동작 원리, clearfix, 현재의 사용 범위 |
| [19. Flexbox](19-CSS-Flexbox) | 1차원 레이아웃, 컨테이너 속성과 아이템 속성 전체 |
| [20. Grid](20-CSS-Grid) | 2차원 레이아웃, 트랙 정의, 영역 이름, 자동 배치 |
| [21. 반응형 웹과 미디어 쿼리](21-CSS-Responsive-Web) | 뷰포트 메타 태그, 미디어 쿼리, 모바일 우선 설계 |

### 5부. 심화

| 페이지 | 다루는 내용 |
| --- | --- |
| [22. transition, transform, animation](22-CSS-Transition-Transform-Animation) | 전환 효과, 변형, 키프레임 애니메이션 |
| [23. CSS 변수와 최신 기능](23-CSS-Variables-and-Modern-Features) | 사용자 정의 속성, 다크 모드, aspect-ratio, object-fit |
| [24. Sass(SCSS) 입문](24-Sass-SCSS) | 변수, 중첩, 믹스인, 파일 분할, 컴파일 |

### 6부. 학습 안내

| 페이지 | 다루는 내용 |
| --- | --- |
| [25. 학습 로드맵과 참고 자료](25-Learning-Roadmap) | 단계별 학습 순서, 실습 프로젝트, 개발 도구, 공식 문서 |

## 표기 규칙

- 코드 블록 안의 `/* ... */` 와 `<!-- ... -->` 는 설명을 위한 주석입니다. 실제 코드에 그대로 포함해도 동작에는 영향이 없습니다.
- 속성 표의 "기본값" 은 개발자가 아무 값도 지정하지 않았을 때 브라우저가 적용하는 값입니다.
- 브라우저 지원 여부가 갈리는 기능에는 별도로 표시했습니다. 표시가 없는 기능은 현재 사용되는 주요 브라우저에서 모두 동작합니다.
