# 23. CSS 변수와 최신 기능

이 페이지에서는 CSS 사용자 정의 속성(변수)과, 최근 CSS 에 추가되어 실무에서 유용하게 쓰이는 기능들을 다룹니다.

## CSS 사용자 정의 속성

흔히 CSS 변수라고 부릅니다. 값을 한 곳에 정의해 두고 여러 곳에서 참조합니다.

### 선언과 사용

```css
:root {
  --brand-color: #1a4f8a;
  --space-md: 16px;
  --font-body: "Noto Sans KR", sans-serif;
}

.btn {
  background: var(--brand-color);
  padding: var(--space-md);
  font-family: var(--font-body);
}
```

이름은 반드시 `--` 로 시작해야 하고 대소문자를 구분합니다. `--brandColor` 와 `--brandcolor` 는 서로 다른 변수입니다.

`:root` 는 문서의 최상위 요소, 즉 `<html>` 을 선택하는 의사 클래스입니다. 여기에 선언하면 문서 전체에서 사용할 수 있습니다.

### 기본값 지정

`var()` 의 두 번째 인자는 변수가 정의되지 않았을 때 사용할 값입니다.

```css
.box {
  color: var(--text-color, #333);
  padding: var(--gap, var(--space-md, 8px));   /* 중첩할 수 있습니다 */
}
```

### 상속되는 성질

CSS 변수는 일반 속성처럼 상속됩니다. 특정 영역에서만 값을 바꿀 수 있습니다.

```css
:root { --card-bg: #fff; }

.dark-section {
  --card-bg: #1f2937;   /* 이 안의 모든 .card 에 적용됩니다 */
  --text: #e5e7eb;
}

.card { background: var(--card-bg); }
```

이 성질이 전처리기 변수와의 가장 큰 차이입니다. Sass 의 `$변수` 는 컴파일 시점에 값이 확정되지만, CSS 변수는 실행 중에 계산되므로 요소마다 다른 값을 가질 수 있습니다.

### 컴포넌트 단위 변수

컴포넌트마다 조정 가능한 값을 변수로 노출하면 재사용이 쉬워집니다.

```css
.btn {
  --btn-bg: #1a4f8a;
  --btn-color: #fff;
  --btn-padding: 10px 20px;

  background: var(--btn-bg);
  color: var(--btn-color);
  padding: var(--btn-padding);
  border: none;
  border-radius: 6px;
}

.btn--danger { --btn-bg: #dc2626; }
.btn--large  { --btn-padding: 16px 32px; }
.btn--ghost  { --btn-bg: transparent; --btn-color: #1a4f8a; }
```

변형마다 여러 속성을 다시 쓰지 않고 변수 하나만 바꾸면 됩니다.

### JavaScript 에서 다루기

```javascript
const root = document.documentElement;

// 읽기
const color = getComputedStyle(root).getPropertyValue('--brand-color').trim();

// 쓰기
root.style.setProperty('--brand-color', '#dc2626');

// 삭제
root.style.removeProperty('--brand-color');
```

실행 중에 값을 바꿀 수 있으므로 테마 전환, 사용자 설정 반영에 유용합니다.

### `calc()` 와 함께 쓰기

```css
:root {
  --base: 8px;
}

.card {
  padding: calc(var(--base) * 2);      /* 16px */
  margin-bottom: calc(var(--base) * 3); /* 24px */
}
```

단위가 없는 숫자를 변수에 담아 두면 여러 단위와 조합할 수 있습니다.

```css
:root { --scale: 1.25; }
h2 { font-size: calc(1rem * var(--scale) * var(--scale)); }
```

### `@property` 로 변수의 타입 지정

기본 CSS 변수는 모두 문자열로 취급되므로 애니메이션할 수 없습니다. `@property` 로 타입을 선언하면 전환이 가능해집니다.

```css
@property --gradient-angle {
  syntax: "<angle>";
  initial-value: 0deg;
  inherits: false;
}

.box {
  background: linear-gradient(var(--gradient-angle), #06c, #0c6);
  transition: --gradient-angle 0.5s;
}

.box:hover {
  --gradient-angle: 180deg;
}
```

`syntax` 에는 `<color>`, `<length>`, `<number>`, `<percentage>`, `<angle>`, `<time>` 등을 지정할 수 있습니다.

## 다크 모드

### 운영체제 설정 따르기

```css
:root {
  --bg: #ffffff;
  --text: #1f2937;
  --surface: #f8fafc;
  --border: #e5e7eb;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #111827;
    --text: #e5e7eb;
    --surface: #1f2937;
    --border: #374151;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}
```

### 사용자가 직접 고르게 하기

`data-theme` 속성으로 제어하면 사용자가 선택할 수 있습니다.

```css
:root {
  --bg: #fff;
  --text: #1f2937;
}

[data-theme="dark"] {
  --bg: #111827;
  --text: #e5e7eb;
}

/* 사용자가 고르지 않았다면 운영체제 설정을 따릅니다 */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #111827;
    --text: #e5e7eb;
  }
}
```

```javascript
document.documentElement.setAttribute('data-theme', 'dark');
localStorage.setItem('theme', 'dark');
```

### `color-scheme`

브라우저의 기본 UI 요소(스크롤바, 입력 필드, 체크박스)의 색도 함께 바꿉니다.

```css
:root { color-scheme: light dark; }
```

이 선언이 없으면 배경은 어두운데 스크롤바와 입력란만 밝게 남는 문제가 생깁니다.

## `aspect-ratio`

요소의 가로세로 비율을 고정합니다.

```css
.video { aspect-ratio: 16 / 9; }
.square { aspect-ratio: 1; }
.card-img { aspect-ratio: 4 / 3; object-fit: cover; }
```

예전에는 `padding-top: 56.25%` 같은 기법을 썼습니다. `padding` 의 백분율이 부모 너비를 기준으로 한다는 성질을 이용한 방법이었으나, `aspect-ratio` 를 쓰면 의도가 그대로 드러납니다.

너비와 높이 가운데 하나만 지정하면 나머지가 비율에 맞춰 계산됩니다. 둘 다 지정하면 `aspect-ratio` 가 무시됩니다.

## `object-fit` 과 `object-position`

`img` 와 `video` 의 내용이 지정된 크기에 어떻게 맞춰질지 정합니다. [16. display 와 요소의 흐름](16-CSS-Display-and-Flow) 에서 다룬 내용입니다.

```css
.thumb {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  object-position: center top;   /* 인물 사진에서 얼굴이 잘리지 않게 합니다 */
}
```

## 논리적 속성

글의 진행 방향을 기준으로 방향을 지정합니다. 왼쪽에서 오른쪽으로 쓰는 언어와 오른쪽에서 왼쪽으로 쓰는 언어를 함께 지원할 때 유용합니다.

| 물리적 속성 | 논리적 속성 |
| --- | --- |
| `margin-left`, `margin-right` | `margin-inline-start`, `margin-inline-end` |
| `margin-top`, `margin-bottom` | `margin-block-start`, `margin-block-end` |
| `padding-left/right` | `padding-inline-start/end` |
| `width` | `inline-size` |
| `height` | `block-size` |
| `text-align: left` | `text-align: start` |
| `border-left` | `border-inline-start` |

한 방향 언어만 지원하더라도 다음 단축 표기는 편리합니다.

```css
.container { margin-inline: auto; }        /* 좌우 auto */
.section   { padding-block: 40px; }        /* 상하 40px */
.card      { padding-inline: 20px; }       /* 좌우 20px */
```

`margin: 0 auto` 대신 `margin-inline: auto` 를 쓰면 상하 마진을 건드리지 않습니다.

## `:has()` 부모 선택자

자손의 조건으로 부모를 선택합니다. 오랫동안 CSS 에 없던 기능이며 최근에 추가되었습니다.

```css
/* 이미지를 포함한 카드만 다르게 처리합니다 */
.card:has(img) { padding-top: 0; }

/* 체크된 입력을 가진 label 을 강조합니다 */
label:has(input:checked) { font-weight: 700; background: #eff6ff; }

/* 필수 입력란이 있는 폼 그룹에 표시를 붙입니다 */
.field:has([required]) .label::after { content: " *"; color: #dc2626; }

/* 바로 다음에 h3 가 오는 h2 의 아래 여백을 줄입니다 */
h2:has(+ h3) { margin-bottom: 8px; }

/* 자식이 없는 목록을 숨깁니다 */
ul:not(:has(li)) { display: none; }
```

`:has()` 의 명시도는 괄호 안에서 가장 높은 선택자를 따릅니다.

## `:is()` 와 `:where()`

여러 선택자를 묶어 간결하게 씁니다.

```css
/* 기존 방식 */
article h1, article h2, article h3 { margin-top: 1.5em; }

/* :is() 사용 */
article :is(h1, h2, h3) { margin-top: 1.5em; }

/* 복잡한 조합에서 특히 유용합니다 */
:is(header, main, footer) :is(h1, h2) a { color: inherit; }
```

두 선택자의 차이는 명시도입니다. `:is()` 는 괄호 안에서 가장 높은 명시도를 따르고, `:where()` 는 항상 0 입니다.

```css
:where(h1, h2, h3) { margin: 0; }   /* 명시도 0. 쉽게 덮어쓸 수 있습니다 */
```

기본 스타일이나 라이브러리를 만들 때는 `:where()` 를 쓰면 사용자가 별다른 노력 없이 값을 바꿀 수 있습니다.

## 중첩

CSS 자체에서 선택자를 중첩할 수 있게 되었습니다. Sass 없이도 같은 구조를 작성할 수 있습니다.

```css
.card {
  padding: 20px;
  border-radius: 12px;

  & h3 {
    margin-top: 0;
  }

  /* & 를 생략할 수 있습니다 */
  p {
    color: #6b7280;
  }

  &:hover {
    box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
  }

  &.featured {
    border-color: #f59e0b;
  }

  @media (min-width: 768px) {
    padding: 32px;
  }
}
```

주의할 점은 `&` 없이 태그 이름을 바로 쓰면 자손 선택자가 된다는 것입니다. `&h3` 처럼 붙여 쓰는 형태는 유효하지 않습니다.

중첩을 세 단계 이상 깊게 하면 명시도가 높아지고 최종 선택자를 파악하기 어려워집니다. 두 단계 정도로 제한하는 편이 좋습니다.

## 컨테이너 쿼리

부모 요소의 크기를 기준으로 스타일을 적용합니다. [21. 반응형 웹과 미디어 쿼리](21-CSS-Responsive-Web) 에서 다룬 내용입니다.

```css
.wrapper { container-type: inline-size; container-name: card; }

@container card (min-width: 400px) {
  .card { grid-template-columns: 120px 1fr; }
}
```

## 캐스케이드 레이어

`@layer` 로 우선순위 그룹을 만듭니다. [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity) 에서 다룬 내용입니다.

```css
@layer reset, base, components, utilities;
```

## `@supports`

브라우저가 특정 CSS 를 지원하는지 확인합니다.

```css
@supports (display: grid) {
  .layout { display: grid; }
}

@supports not (display: grid) {
  .layout { display: flex; flex-wrap: wrap; }
}

@supports (backdrop-filter: blur(10px)) or (-webkit-backdrop-filter: blur(10px)) {
  .glass { backdrop-filter: blur(10px); }
}

/* 선택자 지원 여부도 확인할 수 있습니다 */
@supports selector(:has(a)) {
  .card:has(img) { padding-top: 0; }
}
```

## 스크롤 관련

```css
/* 부드러운 스크롤 */
html { scroll-behavior: smooth; }

/* 고정 헤더에 제목이 가리지 않게 합니다 */
section { scroll-margin-top: 80px; }

/* 스크롤 스냅: 카드가 한 장씩 딱 맞게 멈춥니다 */
.slider {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: 16px;
}
.slide {
  flex: 0 0 80%;
  scroll-snap-align: center;
}

/* 스크롤바 여백을 미리 확보해 내용이 흔들리지 않게 합니다 */
html { scrollbar-gutter: stable; }
```

`scroll-behavior: smooth` 는 `prefers-reduced-motion` 을 고려해 지정하는 편이 좋습니다.

```css
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}
```

## `accent-color`

체크박스, 라디오 버튼, 슬라이더 같은 기본 UI 요소의 강조 색을 바꿉니다.

```css
:root { accent-color: #1a4f8a; }
```

한 줄로 폼 요소의 색을 브랜드 색에 맞출 수 있습니다. 예전에는 기본 요소를 숨기고 직접 그려야 했습니다.

## 그 밖의 유용한 속성

```css
/* 텍스트 여러 줄 말줄임 */
.clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* 마우스 이벤트를 통과시킵니다 */
.overlay { pointer-events: none; }

/* 사용자가 선택할 수 없게 합니다 */
.no-select { user-select: none; }

/* 요소의 크기 조절 손잡이 */
textarea { resize: vertical; }

/* 커서 모양 */
.clickable { cursor: pointer; }
.disabled  { cursor: not-allowed; }

/* 모양대로 잘라 내기 */
.clip { clip-path: polygon(50% 0%, 100% 100%, 0% 100%); }

/* 렌더링 최적화. 화면 밖 요소의 그리기를 건너뜁니다 */
.long-list-item {
  content-visibility: auto;
  contain-intrinsic-size: auto 200px;
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS 변수와 최신 기능</title>
  <style>
    /* 디자인 토큰 */
    :root {
      color-scheme: light dark;

      --brand-h: 210;
      --brand: hsl(var(--brand-h) 70% 40%);
      --brand-dark: hsl(var(--brand-h) 70% 28%);

      --bg: #ffffff;
      --surface: #f8fafc;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;

      --space-1: 0.25rem;
      --space-2: 0.5rem;
      --space-3: 1rem;
      --space-4: 1.5rem;
      --space-5: 2rem;

      --radius: 12px;
      --shadow: 0 2px 8px rgb(0 0 0 / 8%);

      accent-color: var(--brand);
    }

    [data-theme="dark"] {
      --bg: #111827;
      --surface: #1f2937;
      --text: #e5e7eb;
      --muted: #9ca3af;
      --border: #374151;
      --brand: hsl(var(--brand-h) 70% 62%);
      --shadow: 0 2px 8px rgb(0 0 0 / 40%);
    }

    @media (prefers-color-scheme: dark) {
      :root:not([data-theme="light"]) {
        --bg: #111827;
        --surface: #1f2937;
        --text: #e5e7eb;
        --muted: #9ca3af;
        --border: #374151;
        --brand: hsl(var(--brand-h) 70% 62%);
      }
    }

    * { box-sizing: border-box; }

    body {
      font-family: "Noto Sans KR", sans-serif;
      line-height: 1.7;
      background: var(--bg);
      color: var(--text);
      margin: 0;
      padding-block: var(--space-5);
      transition: background-color 0.3s, color 0.3s;
    }

    .container {
      width: min(100% - 2rem, 860px);
      margin-inline: auto;
    }

    h2 { margin-block: var(--space-5) var(--space-3); }

    /* 컴포넌트 변수로 만든 버튼 */
    .btn {
      --btn-bg: var(--brand);
      --btn-color: #fff;
      --btn-padding: 10px 20px;

      display: inline-block;
      background: var(--btn-bg);
      color: var(--btn-color);
      padding: var(--btn-padding);
      border: 1px solid transparent;
      border-radius: 8px;
      font-size: 1rem;
      cursor: pointer;
      transition: background-color 0.2s;
    }
    .btn--danger { --btn-bg: #dc2626; }
    .btn--large  { --btn-padding: 14px 28px; }
    .btn--ghost  { --btn-bg: transparent; --btn-color: var(--brand); border-color: var(--brand); }

    /* 중첩 문법 */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: var(--space-4);
      box-shadow: var(--shadow);

      & h3 { margin-top: 0; }
      & p  { color: var(--muted); }

      &:has(img) {
        padding-top: 0;
        overflow: hidden;
      }

      & img {
        width: calc(100% + var(--space-4) * 2);
        margin-inline: calc(var(--space-4) * -1);
        aspect-ratio: 16 / 9;
        object-fit: cover;
        display: block;
        margin-bottom: var(--space-3);
      }
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: var(--space-3);
    }

    /* :has() 로 만든 폼 표시 */
    .field { margin-bottom: var(--space-3); }
    .field:has([required]) label::after { content: " *"; color: #dc2626; }
    .field:has(input:focus) label { color: var(--brand); font-weight: 700; }
    .field input {
      width: 100%;
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--bg);
      color: var(--text);
    }

    /* 스크롤 스냅 슬라이더 */
    .slider {
      display: flex;
      gap: var(--space-3);
      overflow-x: auto;
      scroll-snap-type: x mandatory;
      padding-bottom: var(--space-2);
    }
    .slide {
      flex: 0 0 70%;
      scroll-snap-align: center;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: var(--space-4);
      display: grid;
      place-items: center;
      min-height: 140px;
    }

    /* @supports */
    @supports not (aspect-ratio: 1) {
      .card img { height: 180px; }
    }

    @media (prefers-reduced-motion: no-preference) {
      html { scroll-behavior: smooth; }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>CSS 변수와 최신 기능</h1>

    <p>
      <button class="btn" onclick="toggleTheme()">테마 전환</button>
      <button class="btn btn--danger">삭제</button>
      <button class="btn btn--ghost">취소</button>
      <button class="btn btn--large">큰 버튼</button>
    </p>

    <h2>카드</h2>
    <div class="cards">
      <div class="card">
        <h3>변수만 바꾸는 변형</h3>
        <p>--btn-bg 하나만 바꾸면 버튼의 모양이 달라집니다.</p>
      </div>
      <div class="card">
        <img src="https://picsum.photos/id/25/600/340" alt="">
        <h3>:has(img)</h3>
        <p>이미지를 포함한 카드만 위쪽 여백을 없앴습니다.</p>
      </div>
      <div class="card">
        <h3>중첩 문법</h3>
        <p>Sass 없이 CSS 자체에서 선택자를 중첩했습니다.</p>
      </div>
    </div>

    <h2>폼</h2>
    <div class="field">
      <label for="name">이름</label>
      <input id="name" type="text" required>
    </div>
    <div class="field">
      <label for="nick">별명</label>
      <input id="nick" type="text">
    </div>
    <p>
      <label><input type="checkbox" checked> accent-color 가 적용된 체크박스</label>
    </p>

    <h2>스크롤 스냅</h2>
    <div class="slider">
      <div class="slide">슬라이드 1</div>
      <div class="slide">슬라이드 2</div>
      <div class="slide">슬라이드 3</div>
      <div class="slide">슬라이드 4</div>
    </div>
  </div>

  <script>
    function toggleTheme() {
      const root = document.documentElement;
      const next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      root.setAttribute('data-theme', next);
      localStorage.setItem('theme', next);
    }

    const saved = localStorage.getItem('theme');
    if (saved) document.documentElement.setAttribute('data-theme', saved);
  </script>
</body>
</html>
```

## 자주 하는 실수

1. **변수 이름의 하이픈 두 개를 빠뜨립니다.** `-brand` 나 `brand` 는 사용자 정의 속성이 아닙니다.
2. **`var()` 없이 변수 이름을 그대로 씁니다.** `color: --brand;` 는 동작하지 않습니다.
3. **변수에 단위를 포함시켰는데 `calc()` 에서 다시 단위를 붙입니다.** `--gap: 16px` 에 `calc(var(--gap)px)` 를 쓰면 무효가 됩니다.
4. **미디어 쿼리의 조건에 CSS 변수를 씁니다.** `@media (min-width: var(--bp))` 는 동작하지 않습니다.
5. **다크 모드에서 `color-scheme` 을 지정하지 않습니다.** 스크롤바와 입력란만 밝게 남습니다.
6. **`aspect-ratio` 와 함께 `width` 와 `height` 를 둘 다 지정합니다.** `aspect-ratio` 가 무시됩니다.
7. **중첩을 깊게 합니다.** 명시도가 높아지고 최종 선택자를 파악하기 어려워집니다.
8. **`:has()` 를 지원 확인 없이 필수 기능에 사용합니다.** `@supports selector(:has(a))` 로 확인하시기 바랍니다.

## 연습 과제

1. 색상과 간격을 CSS 변수로 정의하고, 값 하나만 바꿔 페이지 전체의 인상이 달라지는지 확인하시기 바랍니다.
2. 버튼 컴포넌트를 만들고 변수만 바꾸는 방식으로 세 가지 변형을 만드시기 바랍니다.
3. `prefers-color-scheme` 과 `data-theme` 을 함께 사용하는 다크 모드를 구현하시기 바랍니다. `color-scheme` 을 지웠을 때 스크롤바가 어떻게 되는지도 확인합니다.
4. `:has()` 로 이미지가 있는 카드와 없는 카드를 다르게 표시하시기 바랍니다.
5. CSS 중첩 문법으로 카드 컴포넌트를 작성하고, 개발자 도구에서 최종 선택자가 어떻게 계산되는지 확인하시기 바랍니다.
6. `scroll-snap-type` 으로 가로 슬라이더를 만드시기 바랍니다.
7. JavaScript 로 CSS 변수 값을 바꿔 실행 중에 색이 변하는 기능을 만드시기 바랍니다.
8. `@supports` 로 `:has()` 지원 여부를 확인하고, 지원하지 않을 때의 대체 스타일을 작성하시기 바랍니다.

## 관련 페이지

- [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity)
- [12. 단위와 색상](12-CSS-Units-and-Colors)
- [24. Sass(SCSS) 입문](24-Sass-SCSS)
