# 12. 단위와 색상

이 페이지에서는 CSS 에서 크기를 나타내는 단위와 색을 표현하는 방법, 그리고 값을 계산하는 함수를 다룹니다.

## 절대 단위

기준이 고정되어 있어 환경이 달라져도 같은 크기를 유지하는 단위입니다.

| 단위 | 의미 | 비고 |
| --- | --- | --- |
| `px` | 픽셀 | 화면에서 사실상 유일하게 쓰이는 절대 단위입니다 |
| `pt` | 포인트, 1/72 인치 | 인쇄용 스타일에서 사용합니다 |
| `cm`, `mm`, `in` | 센티미터, 밀리미터, 인치 | 인쇄용입니다 |
| `pc` | 파이카, 12pt | 거의 쓰이지 않습니다 |

CSS 의 `px` 는 물리적인 화면 픽셀 하나가 아니라 CSS 픽셀이라는 논리적 단위입니다. 고해상도 화면에서는 CSS 픽셀 하나가 실제 화면 픽셀 여러 개로 표시됩니다. 덕분에 해상도가 달라도 글자 크기가 일정하게 유지됩니다.

## 상대 단위

기준값에 따라 계산되는 단위입니다. 반응형 화면을 만들 때 중요합니다.

### `em`

**부모 요소의 `font-size`** 를 기준으로 합니다. 단, `font-size` 에 `em` 을 쓰면 부모 기준이고, 다른 속성에 쓰면 자기 자신의 `font-size` 기준입니다.

```css
.parent { font-size: 16px; }
.child  { font-size: 1.5em; }   /* 16px × 1.5 = 24px */
.child  { padding: 1em; }        /* 자신의 font-size 인 24px 기준 → 24px */
```

`em` 은 중첩되면 값이 누적됩니다.

```html
<div class="a">
  <div class="a">
    <div class="a">글자</div>
  </div>
</div>
```

```css
.a { font-size: 1.2em; }
```

바깥부터 순서대로 16 × 1.2 = 19.2px, 19.2 × 1.2 = 23.04px, 23.04 × 1.2 ≈ 27.65px 가 됩니다. 의도하지 않은 누적을 피하려면 `rem` 을 쓰는 편이 안전합니다.

### `rem`

root em 의 약자로, **루트 요소(`<html>`)의 `font-size`** 를 기준으로 합니다. 중첩과 무관하게 항상 같은 기준을 가지므로 예측하기 쉽습니다.

```css
html { font-size: 16px; }   /* 대부분의 브라우저 기본값입니다 */

h1 { font-size: 2rem; }      /* 32px */
p  { font-size: 1rem; }      /* 16px */
.small { font-size: 0.875rem; }  /* 14px */
```

`rem` 을 쓰는 가장 큰 이유는 접근성입니다. 사용자가 브라우저 설정에서 기본 글꼴 크기를 키우면 `rem` 으로 지정한 모든 크기가 함께 커집니다. `px` 로 지정하면 사용자 설정이 무시됩니다.

`html { font-size: 62.5%; }` 로 지정해 1rem 을 10px 로 만드는 방법이 널리 쓰였습니다. 계산은 편해지지만 사용자가 설정한 기본 크기를 축소하는 셈이 되므로, 최근에는 권장되지 않습니다.

### `%`

부모 요소의 같은 속성 값을 기준으로 합니다. 다만 속성마다 기준이 다르므로 주의가 필요합니다.

| 속성 | 기준 |
| --- | --- |
| `width`, `padding-left/right`, `margin-left/right` | 부모의 **너비** |
| `height` | 부모의 **높이** |
| `padding-top/bottom`, `margin-top/bottom` | 부모의 **너비** |
| `font-size` | 부모의 `font-size` |
| `line-height` | 자신의 `font-size` |

상하 `padding` 과 `margin` 이 부모의 **너비**를 기준으로 한다는 점이 특히 헷갈립니다. 이 성질을 이용하면 비율이 고정된 상자를 만들 수 있습니다. 다만 최근에는 `aspect-ratio` 를 쓰는 편이 간단합니다.

`height: 100%` 는 부모에게 명시적인 높이가 있어야 동작합니다. 부모의 높이가 `auto` 이면 기준이 없어 무시됩니다.

### 뷰포트 단위

뷰포트(viewport)란 브라우저에서 웹 페이지가 표시되는 영역을 말합니다.

| 단위 | 기준 |
| --- | --- |
| `vw` | 뷰포트 너비의 1% |
| `vh` | 뷰포트 높이의 1% |
| `vmin` | `vw` 와 `vh` 가운데 작은 쪽 |
| `vmax` | `vw` 와 `vh` 가운데 큰 쪽 |

```css
.hero {
  width: 100vw;
  height: 100vh;    /* 화면 전체를 채웁니다 */
}
```

모바일 브라우저에서는 주소 표시줄이 스크롤에 따라 나타나고 사라지므로 `100vh` 가 화면보다 커 보이는 문제가 있습니다. 이를 해결하기 위한 단위가 추가되었습니다.

| 단위 | 의미 |
| --- | --- |
| `svh` | 주소 표시줄이 보이는 상태의 높이(small viewport height) |
| `lvh` | 주소 표시줄이 숨겨진 상태의 높이(large viewport height) |
| `dvh` | 현재 상태에 따라 변하는 높이(dynamic viewport height) |

```css
.full-screen { height: 100dvh; }
```

`100vw` 는 세로 스크롤바의 너비를 포함하므로, 스크롤이 생기는 페이지에서 가로 스크롤이 함께 나타날 수 있습니다. 전체 너비가 필요하다면 `width: 100%` 를 쓰는 편이 안전합니다.

### 그 밖의 상대 단위

| 단위 | 기준 |
| --- | --- |
| `ch` | 현재 글꼴에서 숫자 0 한 글자의 너비 |
| `ex` | 현재 글꼴에서 소문자 x 의 높이 |
| `lh` | 현재 요소의 `line-height` |

`ch` 는 읽기 좋은 본문 너비를 지정할 때 유용합니다. 한 줄에 45자에서 75자 정도가 읽기 좋다고 알려져 있습니다.

```css
article { max-width: 65ch; }
```

### 단위를 고르는 기준

| 대상 | 권장 단위 | 이유 |
| --- | --- | --- |
| 글자 크기 | `rem` | 사용자의 브라우저 설정을 존중합니다 |
| 여백(`margin`, `padding`) | `rem` 또는 `px` | 일관된 간격 체계를 만들기 쉽습니다 |
| 글자 주변의 여백 | `em` | 글자 크기에 비례해 함께 조정됩니다 |
| 테두리 두께 | `px` | 확대되면 오히려 어색합니다 |
| 레이아웃 너비 | `%`, `fr`, `vw` | 화면 크기에 따라 유연하게 변합니다 |
| 최대 너비 | `ch` 또는 `px` | 읽기 좋은 폭을 제한합니다 |

## 색상 표현

### 색상 이름

CSS 에는 미리 정의된 색상 이름이 147개 있습니다.

```css
color: red;
color: blue;
background: tomato;
border-color: darkslategray;
color: transparent;   /* 완전히 투명 */
```

이름은 기억하기 쉽지만 정확한 색을 지정할 수 없으므로 실무에서는 제한적으로 사용합니다.

### 16진수 표기

`#` 뒤에 빨강, 초록, 파랑 값을 두 자리 16진수로 적습니다. 각 값의 범위는 `00` 부터 `ff` 까지, 즉 10진수로 0 부터 255 까지입니다.

```css
color: #ff0000;   /* 빨강 */
color: #00ff00;   /* 초록 */
color: #0000ff;   /* 파랑 */
color: #000000;   /* 검정 */
color: #ffffff;   /* 흰색 */
color: #333333;   /* 짙은 회색 */
```

세 자리로 줄여 쓸 수 있습니다. 각 자리를 두 번 반복한 값과 같습니다.

```css
color: #f00;      /* #ff0000 과 같습니다 */
color: #333;      /* #333333 과 같습니다 */
```

여덟 자리로 쓰면 마지막 두 자리가 투명도가 됩니다.

```css
background: #00000080;   /* 검정, 투명도 약 50% */
```

### `rgb()` 와 `rgba()`

빨강, 초록, 파랑을 0 부터 255 까지의 값으로 지정합니다.

```css
color: rgb(255, 0, 0);
background: rgba(0, 0, 0, 0.5);   /* 네 번째 값은 알파(불투명도)입니다 */

/* 최신 표기: 쉼표 없이 공백으로 구분하고 알파는 슬래시 뒤에 씁니다 */
color: rgb(255 0 0);
background: rgb(0 0 0 / 50%);
```

알파 값은 0(완전 투명)부터 1(완전 불투명)까지입니다.

`rgba()` 와 `opacity` 의 차이를 알아 두어야 합니다. `background: rgba(0,0,0,0.5)` 는 배경색만 반투명하게 만들고 안의 글자는 선명하게 유지합니다. `opacity: 0.5` 는 요소 전체와 그 안의 모든 자손을 반투명하게 만듭니다.

```css
/* 배경만 반투명. 글자는 선명합니다 */
.overlay { background: rgba(0, 0, 0, 0.6); color: #fff; }

/* 요소 전체가 반투명. 글자도 흐려집니다 */
.faded { opacity: 0.6; }
```

### `hsl()` 과 `hsla()`

색상(hue), 채도(saturation), 명도(lightness)로 색을 지정합니다. 사람이 색을 조절하기에 직관적입니다.

```css
color: hsl(0, 100%, 50%);      /* 빨강 */
color: hsl(120, 100%, 50%);    /* 초록 */
color: hsl(240, 100%, 50%);    /* 파랑 */
background: hsla(210, 50%, 40%, 0.8);

/* 최신 표기 */
color: hsl(210 50% 40% / 80%);
```

| 값 | 범위 | 의미 |
| --- | --- | --- |
| 색상 | 0 ~ 360 | 색상환의 각도입니다. 0 은 빨강, 120 은 초록, 240 은 파랑입니다 |
| 채도 | 0% ~ 100% | 0% 는 회색, 100% 는 선명한 색입니다 |
| 명도 | 0% ~ 100% | 0% 는 검정, 50% 는 순수한 색, 100% 는 흰색입니다 |

같은 색상 계열에서 밝기만 다른 색을 만들 때 특히 편리합니다.

```css
:root {
  --brand:        hsl(210, 70%, 45%);
  --brand-light:  hsl(210, 70%, 65%);
  --brand-dark:   hsl(210, 70%, 30%);
}
```

### 최신 색상 함수

```css
/* 기존 색을 기준으로 변형합니다 */
color: hsl(from #0066cc h s calc(l + 20%));

/* 두 색을 섞습니다 */
background: color-mix(in srgb, #0066cc 70%, white);

/* 더 넓은 색 영역을 사용합니다 */
color: oklch(0.7 0.15 220);
```

`color-mix()` 와 `oklch()` 는 주요 브라우저의 최신 버전에서 지원됩니다. 오래된 환경까지 지원해야 한다면 대체 값을 함께 지정하시기 바랍니다.

```css
.btn {
  background: #4d94ff;                                /* 대체 값 */
  background: color-mix(in srgb, #0066cc 70%, white); /* 지원되면 이 값이 적용됩니다 */
}
```

### `currentColor`

그 요소에 적용된 `color` 값을 참조하는 키워드입니다.

```css
.btn {
  color: #06c;
  border: 2px solid currentColor;   /* 글자색과 같은 테두리 */
}

.btn:hover {
  color: #049;   /* 테두리 색도 함께 바뀝니다 */
}
```

인라인 SVG 아이콘에서도 유용합니다. `stroke="currentColor"` 로 지정하면 CSS 의 `color` 만으로 아이콘 색을 제어할 수 있습니다.

## 계산 함수

### `calc()`

서로 다른 단위를 섞어 계산합니다.

```css
.sidebar { width: calc(100% - 240px); }
.title   { font-size: calc(1.5rem + 1vw); }
.box     { height: calc(100vh - 80px); }
```

주의할 점은 다음과 같습니다. `+` 와 `-` 앞뒤에는 반드시 공백을 넣어야 합니다. `calc(100%-20px)` 은 무효입니다. `*` 와 `/` 에는 공백이 없어도 되지만 일관성을 위해 넣는 편이 좋습니다. `/` 뒤에는 단위 없는 숫자만 올 수 있습니다.

중첩해서 쓸 수 있고 CSS 변수와 함께 쓸 수 있습니다.

```css
:root { --gap: 16px; --columns: 3; }

.item {
  width: calc((100% - var(--gap) * (var(--columns) - 1)) / var(--columns));
}
```

### `min()`, `max()`, `clamp()`

```css
/* 둘 중 작은 값을 사용합니다 */
width: min(90%, 1200px);

/* 둘 중 큰 값을 사용합니다 */
width: max(300px, 50%);

/* 최솟값, 기본값, 최댓값을 지정합니다 */
font-size: clamp(1rem, 2.5vw, 2rem);
width: clamp(320px, 90%, 1200px);
```

`clamp(a, b, c)` 는 `max(a, min(b, c))` 와 같습니다. 값 b 가 a 보다 작으면 a 를, c 보다 크면 c 를 사용합니다.

`clamp()` 를 쓰면 미디어 쿼리 없이도 화면 크기에 따라 부드럽게 변하는 글자 크기를 만들 수 있습니다.

```css
h1 { font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3.5rem); }
```

다만 뷰포트 단위만 쓰면 사용자가 브라우저 글꼴 크기를 키워도 반응하지 않습니다. 위 예시처럼 `rem` 을 함께 더하면 두 가지 요구를 모두 만족할 수 있습니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>단위와 색상</title>
  <style>
    :root {
      /* 색상 체계 */
      --brand-h: 210;
      --brand:       hsl(var(--brand-h) 70% 45%);
      --brand-light: hsl(var(--brand-h) 70% 92%);
      --brand-dark:  hsl(var(--brand-h) 70% 30%);
      --text:        #222;
      --text-muted:  #6b7280;
      --border:      #e5e7eb;

      /* 간격 체계 */
      --space-1: 0.25rem;
      --space-2: 0.5rem;
      --space-3: 1rem;
      --space-4: 1.5rem;
      --space-5: 2rem;
    }

    * { box-sizing: border-box; }

    body {
      font-family: "Noto Sans KR", sans-serif;
      color: var(--text);
      line-height: 1.7;
      margin: 0;
      padding: var(--space-5) var(--space-3);
    }

    .container {
      width: min(100%, 720px);
      margin-inline: auto;
    }

    h1 {
      /* 화면 크기에 따라 부드럽게 변하는 크기 */
      font-size: clamp(1.75rem, 1.2rem + 2vw, 2.75rem);
      color: var(--brand-dark);
      margin-bottom: var(--space-2);
    }

    .lead {
      font-size: 1.125rem;
      color: var(--text-muted);
      max-width: 60ch;     /* 읽기 좋은 줄 길이 */
    }

    .card {
      border: 1px solid var(--border);
      border-left: 4px solid var(--brand);
      border-radius: 8px;
      padding: var(--space-3);
      margin-top: var(--space-4);
      background: var(--brand-light);
    }

    .btn {
      display: inline-block;
      padding: var(--space-2) var(--space-4);
      color: var(--brand);
      border: 2px solid currentColor;   /* 글자색을 따르는 테두리 */
      border-radius: 6px;
      background: transparent;
      font-size: 1rem;
      cursor: pointer;
    }
    .btn:hover { color: var(--brand-dark); }

    /* 배경만 반투명한 오버레이 */
    .overlay {
      background: rgb(0 0 0 / 65%);
      color: #fff;
      padding: var(--space-3);
      border-radius: 8px;
      margin-top: var(--space-4);
    }

    /* 요소 전체가 반투명 */
    .faded { opacity: 0.45; }

    /* calc 로 남은 너비 계산 */
    .split { display: flex; gap: var(--space-3); margin-top: var(--space-4); }
    .split aside { width: 200px; background: var(--border); padding: var(--space-2); }
    .split main  { width: calc(100% - 200px - var(--space-3)); background: #fafafa; padding: var(--space-2); }
  </style>
</head>
<body>
  <div class="container">
    <h1>단위와 색상 실습</h1>
    <p class="lead">
      이 문단은 최대 60ch 너비로 제한되어 있어 창을 넓혀도 한 줄이 지나치게 길어지지 않습니다.
    </p>

    <div class="card">
      <p>HSL 로 만든 같은 색상 계열의 밝은 배경입니다.</p>
      <button class="btn">currentColor 테두리 버튼</button>
    </div>

    <div class="overlay">
      <p>배경만 반투명하므로 이 글자는 선명하게 보입니다.</p>
    </div>

    <div class="overlay faded">
      <p>opacity 를 적용하면 글자까지 함께 흐려집니다.</p>
    </div>

    <div class="split">
      <aside>고정 200px</aside>
      <main>calc 로 계산한 나머지 너비</main>
    </div>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`calc()` 의 연산자 앞뒤에 공백을 넣지 않습니다.** `calc(100%-20px)` 은 무효이며 조용히 무시됩니다.
2. **`em` 의 중첩 누적을 예상하지 못합니다.** 목록이 중첩되면 글자가 계속 커지거나 작아집니다.
3. **`height: 100%` 가 동작하지 않는 이유를 찾지 못합니다.** 부모에게 명시적인 높이가 있어야 합니다.
4. **상하 `padding` 의 `%` 기준을 높이로 착각합니다.** 부모의 너비가 기준입니다.
5. **`100vw` 때문에 가로 스크롤이 생깁니다.** 스크롤바 너비가 포함되기 때문입니다.
6. **`opacity` 로 배경만 투명하게 만들려고 합니다.** 자손까지 모두 흐려집니다. `rgba()` 를 쓰시기 바랍니다.
7. **글자 크기를 `px` 로만 지정합니다.** 사용자가 브라우저에서 글꼴 크기를 키워도 반영되지 않습니다.
8. **`0` 에 단위를 붙입니다.** 틀린 것은 아니지만 `margin: 0` 처럼 생략하는 편이 관례입니다.

## 연습 과제

1. 세 단계로 중첩된 요소에 `font-size: 1.2em` 을 지정하고 개발자 도구의 Computed 탭에서 실제 픽셀 값을 확인하시기 바랍니다. 같은 실험을 `rem` 으로 반복해 차이를 비교합니다.
2. `height: 100vh` 인 영역을 만들고 모바일 브라우저에서 확인한 뒤 `100dvh` 로 바꿔 차이를 관찰하시기 바랍니다.
3. 같은 색을 이름, 16진수, `rgb()`, `hsl()` 네 가지 방식으로 지정해 결과가 같은지 확인하시기 바랍니다.
4. `rgba()` 로 배경만 반투명하게 만든 상자와 `opacity` 를 적용한 상자를 나란히 놓고 글자의 선명도를 비교하시기 바랍니다.
5. `clamp()` 로 제목 크기를 지정한 뒤 브라우저 창 너비를 바꿔 가며 글자 크기가 어떻게 변하는지 확인하시기 바랍니다.
6. HSL 의 명도 값만 바꿔 하나의 색상에서 밝기가 다른 다섯 가지 색을 만들고, 카드 배경과 테두리에 적용하시기 바랍니다.

## 관련 페이지

- [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity)
- [13. 박스 모델](13-CSS-Box-Model)
- [23. CSS 변수와 최신 기능](23-CSS-Variables-and-Modern-Features)
