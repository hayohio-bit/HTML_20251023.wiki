# 21. 반응형 웹과 미디어 쿼리

반응형 웹(responsive web)이란 하나의 HTML 과 CSS 로 데스크톱, 태블릿, 휴대전화 등 서로 다른 화면 크기에 모두 대응하는 방식을 말합니다. 화면 크기마다 별도의 페이지를 만들지 않고 CSS 만으로 배치를 바꾸는 것이 핵심입니다.

## 뷰포트 메타 태그

반응형 웹의 출발점입니다. 이 한 줄이 없으면 다른 모든 작업이 무의미해집니다.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

이 태그가 없으면 모바일 브라우저는 페이지를 980px 정도의 가상 너비로 그린 뒤 화면에 맞춰 축소해서 보여 줍니다. 데스크톱용 페이지를 그대로 볼 수 있게 하려고 만들어진 동작인데, 반응형으로 만든 페이지에서는 글자가 아주 작게 표시되는 문제를 일으킵니다.

| 값 | 의미 |
| --- | --- |
| `width=device-width` | 뷰포트 너비를 기기의 화면 너비에 맞춥니다 |
| `initial-scale=1.0` | 초기 확대 비율을 1배로 설정합니다 |
| `maximum-scale`, `user-scalable` | 확대 제한입니다. **지정하지 않아야 합니다** |

`user-scalable=no` 나 `maximum-scale=1.0` 을 지정하면 사용자가 화면을 확대할 수 없게 됩니다. 저시력 사용자에게 심각한 장벽이 되므로 사용하지 않아야 합니다.

## 미디어 쿼리

특정 조건에서만 CSS 를 적용하는 문법입니다.

```css
@media (max-width: 768px) {
  .sidebar { display: none; }
}
```

### 기본 문법

```css
@media 미디어타입 and (조건) {
  /* 조건을 만족할 때 적용될 규칙 */
}
```

미디어 타입은 다음과 같습니다.

| 타입 | 대상 |
| --- | --- |
| `all` | 모든 매체(기본값) |
| `screen` | 화면 |
| `print` | 인쇄 |
| `speech` | 음성 합성기 |

미디어 타입을 생략하면 `all` 로 처리되므로, 화면에만 적용할 이유가 없다면 `@media (max-width: 768px)` 처럼 조건만 쓰는 편이 간결합니다.

### 조건

```css
/* 너비 조건 */
@media (max-width: 768px) { }      /* 768px 이하 */
@media (min-width: 769px) { }      /* 769px 이상 */
@media (min-width: 768px) and (max-width: 1024px) { }   /* 사이 구간 */

/* 최신 범위 표기 */
@media (width <= 768px) { }
@media (768px <= width <= 1024px) { }

/* 방향 */
@media (orientation: portrait) { }    /* 세로 화면 */
@media (orientation: landscape) { }   /* 가로 화면 */

/* 화면 밀도 */
@media (min-resolution: 2dppx) { }

/* 여러 조건 중 하나라도 만족(or) */
@media (max-width: 480px), (orientation: portrait) { }

/* 조건을 만족하지 않을 때 */
@media not all and (min-width: 768px) { }
```

`max-width` 와 `min-width` 는 경계값에서 겹치지 않게 지정해야 합니다. `max-width: 768px` 과 `min-width: 768px` 을 함께 쓰면 정확히 768px 일 때 두 규칙이 모두 적용됩니다.

### 사용자 환경 설정 조건

```css
/* 다크 모드 */
@media (prefers-color-scheme: dark) {
  body { background: #1a1a1a; color: #eee; }
}

/* 애니메이션 감소를 선호하는 설정 */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}

/* 명도 대비를 높이는 설정 */
@media (prefers-contrast: more) {
  body { color: #000; background: #fff; }
}
```

`prefers-reduced-motion` 은 접근성 측면에서 중요합니다. 전정기관 장애가 있는 사람은 큰 움직임을 보면 어지러움이나 메스꺼움을 느낍니다. 운영체제에서 동작 줄이기를 켠 사용자에게는 애니메이션을 최소화해야 합니다.

### 입력 방식 조건

```css
/* 마우스처럼 정밀한 포인터가 있는 경우 */
@media (pointer: fine) {
  .btn { padding: 6px 12px; }
}

/* 손가락처럼 정밀도가 낮은 경우 */
@media (pointer: coarse) {
  .btn { padding: 12px 20px; min-height: 44px; }
}

/* 마우스를 올리는 동작이 가능한 경우 */
@media (hover: hover) {
  .card:hover { transform: translateY(-4px); }
}
```

터치 기기에서는 마우스를 올리는 동작이 없습니다. `:hover` 스타일을 지정하면 탭한 뒤 그 상태가 남아 있는 문제가 생기므로, `@media (hover: hover)` 안에 넣는 편이 안전합니다.

## 모바일 우선과 데스크톱 우선

### 모바일 우선

작은 화면용 스타일을 기본으로 작성하고, `min-width` 로 큰 화면 규칙을 추가합니다.

```css
/* 기본: 모바일 */
.container {
  padding: 16px;
}
.cards {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

/* 태블릿 이상 */
@media (min-width: 768px) {
  .container { padding: 24px; }
  .cards { grid-template-columns: repeat(2, 1fr); }
}

/* 데스크톱 이상 */
@media (min-width: 1024px) {
  .container { padding: 32px; max-width: 1200px; margin-inline: auto; }
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```

### 데스크톱 우선

큰 화면용을 기본으로 작성하고 `max-width` 로 작은 화면 규칙을 추가합니다.

```css
.cards { display: grid; grid-template-columns: repeat(3, 1fr); }

@media (max-width: 1023px) {
  .cards { grid-template-columns: repeat(2, 1fr); }
}
@media (max-width: 767px) {
  .cards { grid-template-columns: 1fr; }
}
```

### 어느 쪽을 선택할 것인가

**모바일 우선이 권장됩니다.** 이유는 다음과 같습니다.

기본 스타일이 단순해집니다. 작은 화면에서는 대부분 한 열로 쌓이므로 지정할 것이 적습니다. 큰 화면용 규칙에서 배치를 추가하는 방향이 되므로 CSS 가 덧붙이는 형태가 되어 읽기 쉽습니다. 성능 면에서도 유리합니다. 모바일 기기가 불필요한 규칙을 덜 처리합니다.

이미 데스크톱용으로 만들어진 사이트를 반응형으로 고치는 경우에는 데스크톱 우선이 현실적일 수 있습니다.

## 브레이크포인트

배치가 바뀌는 기준 너비를 브레이크포인트(breakpoint)라고 합니다.

널리 쓰이는 값은 다음과 같습니다.

| 구간 | 너비 | 대상 |
| --- | --- | --- |
| 모바일 | ~ 480px | 휴대전화 세로 |
| 큰 모바일 | 481px ~ 767px | 큰 휴대전화, 휴대전화 가로 |
| 태블릿 | 768px ~ 1023px | 태블릿 |
| 데스크톱 | 1024px ~ 1279px | 노트북 |
| 큰 데스크톱 | 1280px ~ | 데스크톱 모니터 |

다만 이 값들은 절대적인 기준이 아닙니다. **기기 종류가 아니라 내용이 무너지는 지점**을 기준으로 정하는 편이 좋습니다. 브라우저 창을 조금씩 좁혀 가며 배치가 어색해지는 폭을 찾고, 그 지점에 브레이크포인트를 두시기 바랍니다.

브레이크포인트는 적을수록 관리하기 쉽습니다. 두세 개로 충분한 경우가 대부분입니다.

## 미디어 쿼리 없이 반응형 만들기

최근의 CSS 는 미디어 쿼리 없이도 상당한 반응형 동작을 구현할 수 있습니다. 브레이크포인트를 줄일수록 코드가 단순해지므로 우선 검토할 가치가 있습니다.

### `flex-wrap` 과 `flex-basis`

```css
.cards { display: flex; flex-wrap: wrap; gap: 20px; }
.card  { flex: 1 1 280px; }
```

화면 폭에 따라 한 줄에 놓이는 개수가 자동으로 달라집니다.

### `auto-fit` 과 `minmax()`

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 16px;
}
```

### `clamp()`

```css
h1 { font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem); }
.container { width: min(100% - 32px, 1200px); margin-inline: auto; }
.section { padding-block: clamp(2rem, 5vw, 5rem); }
```

### `aspect-ratio`

```css
.video-wrap { aspect-ratio: 16 / 9; }
.thumb { aspect-ratio: 1; object-fit: cover; }
```

## 컨테이너 쿼리

미디어 쿼리는 **뷰포트** 크기를 기준으로 하지만, 컨테이너 쿼리는 **부모 요소**의 크기를 기준으로 합니다.

같은 카드 컴포넌트가 넓은 본문에 놓일 때와 좁은 사이드바에 놓일 때 다르게 보여야 하는 경우, 미디어 쿼리로는 해결할 수 없습니다. 화면 크기는 같기 때문입니다.

```css
/* 1. 컨테이너로 지정합니다 */
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

/* 2. 컨테이너 너비를 기준으로 조건을 겁니다 */
@container card (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 120px 1fr;
    gap: 16px;
  }
}
```

`container-type` 의 값은 다음과 같습니다.

| 값 | 기준 |
| --- | --- |
| `inline-size` | 가로 너비만 |
| `size` | 너비와 높이 모두. 높이를 명시해야 합니다 |
| `normal` | 컨테이너로 쓰지 않습니다 |

컨테이너 쿼리 단위도 사용할 수 있습니다. `cqw`(컨테이너 너비의 1%), `cqh`, `cqi`, `cqb` 가 있습니다.

주요 브라우저의 최신 버전에서 지원됩니다.

## 반응형 이미지

### 기본 설정

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

### `srcset` 으로 크기별 파일 제공

```html
<img src="photo-800.jpg"
     srcset="photo-400.jpg 400w,
             photo-800.jpg 800w,
             photo-1600.jpg 1600w"
     sizes="(max-width: 600px) 100vw, (max-width: 1200px) 50vw, 800px"
     alt="풍경 사진">
```

### `<picture>` 로 구도가 다른 이미지 제공

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-mobile.jpg">
  <img src="hero-desktop.jpg" alt="메인 배너">
</picture>
```

자세한 내용은 [04. 이미지와 링크](04-HTML-Images-and-Links) 를 참고하시기 바랍니다.

## 반응형 표

열이 많은 표는 좁은 화면에서 반드시 넘칩니다. 대응 방법은 세 가지입니다.

### 가로 스크롤

가장 간단하고 데이터의 구조를 유지합니다.

```html
<div class="table-wrap"><table>...</table></div>
```

```css
.table-wrap { overflow-x: auto; }
```

### 카드 형태로 전환

각 행을 하나의 카드처럼 표시합니다. `data-*` 속성에 제목을 담아 두고 `::before` 로 표시합니다.

```html
<td data-label="이름">김철수</td>
```

```css
@media (max-width: 600px) {
  table, thead, tbody, tr, td { display: block; }
  thead { display: none; }
  tr { border: 1px solid #ddd; margin-bottom: 12px; padding: 8px; }
  td { display: flex; justify-content: space-between; padding: 6px 0; }
  td::before { content: attr(data-label); font-weight: bold; }
}
```

이 방식은 표의 의미 구조를 없애므로 스크린 리더 사용자에게는 오히려 불리해질 수 있습니다. 가로 스크롤을 우선 검토하시기 바랍니다.

### 중요하지 않은 열 숨기기

```css
@media (max-width: 600px) {
  .col-optional { display: none; }
}
```

## 반응형 메뉴

좁은 화면에서 메뉴를 접는 패턴입니다. JavaScript 없이 체크박스로 구현할 수 있습니다.

```html
<nav class="nav">
  <input type="checkbox" id="menu-toggle" class="menu-toggle">
  <label for="menu-toggle" class="menu-btn">메뉴</label>
  <ul class="menu">
    <li><a href="#">홈</a></li>
    <li><a href="#">소개</a></li>
    <li><a href="#">문의</a></li>
  </ul>
</nav>
```

```css
.menu-toggle, .menu-btn { display: none; }

.menu { display: flex; gap: 20px; list-style: none; margin: 0; padding: 0; }

@media (max-width: 768px) {
  .menu-btn { display: block; cursor: pointer; padding: 8px 12px; }
  .menu { display: none; flex-direction: column; gap: 0; }
  .menu-toggle:checked ~ .menu { display: flex; }
}
```

접근성을 정확히 갖추려면 `<button aria-expanded>` 와 JavaScript 를 쓰는 편이 낫습니다. 체크박스 방식은 스크린 리더에 메뉴 버튼이 아니라 체크박스로 전달되기 때문입니다.

## 인쇄용 스타일

```css
@media print {
  nav, .sidebar, .ad, footer { display: none; }

  body {
    font-size: 11pt;
    color: #000;
    background: #fff;
  }

  a { text-decoration: underline; }

  /* 링크 주소를 함께 인쇄합니다 */
  a[href^="http"]::after {
    content: " (" attr(href) ")";
    font-size: 9pt;
  }

  /* 제목 뒤에서 페이지가 나뉘지 않게 합니다 */
  h1, h2, h3 { break-after: avoid; }

  /* 표와 이미지가 잘리지 않게 합니다 */
  table, figure { break-inside: avoid; }
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>반응형 웹 실습</title>
  <style>
    :root {
      --space: clamp(1rem, 3vw, 2rem);
      --bg: #fff;
      --text: #1f2937;
      --muted: #6b7280;
      --brand: #1a4f8a;
      --surface: #f8fafc;
      --border: #e5e7eb;
    }

    /* 다크 모드 대응 */
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #111827;
        --text: #e5e7eb;
        --muted: #9ca3af;
        --brand: #60a5fa;
        --surface: #1f2937;
        --border: #374151;
      }
    }

    * { box-sizing: border-box; }

    body {
      font-family: "Noto Sans KR", sans-serif;
      line-height: 1.7;
      margin: 0;
      background: var(--bg);
      color: var(--text);
      word-break: keep-all;
    }

    .container {
      width: min(100% - 2rem, 1100px);
      margin-inline: auto;
    }

    /* 헤더와 반응형 메뉴 */
    .site-header {
      background: var(--brand);
      color: #fff;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      min-height: 56px;
    }
    .logo { font-weight: 700; }
    .menu-toggle { display: none; }
    .menu-btn { display: none; cursor: pointer; padding: 8px 12px; border: 1px solid rgb(255 255 255 / 50%); border-radius: 6px; }
    .menu { display: flex; gap: 20px; list-style: none; margin: 0; padding: 0; }
    .menu a { color: #fff; text-decoration: none; display: block; padding: 8px 0; }

    /* 히어로 */
    .hero {
      padding-block: clamp(2rem, 6vw, 5rem);
      text-align: center;
    }
    .hero h1 {
      font-size: clamp(1.75rem, 1.2rem + 2.5vw, 3rem);
      line-height: 1.25;
      margin: 0 0 0.5em;
    }
    .hero p { color: var(--muted); max-width: 55ch; margin-inline: auto; }

    /* 미디어 쿼리 없는 반응형 카드 */
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: var(--space);
      padding-block: var(--space);
    }
    .card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 20px;
      background: var(--surface);
    }
    .card h3 { margin-top: 0; }

    /* 컨테이너 쿼리를 쓰는 카드 */
    .sidebar-area, .main-area { container-type: inline-size; }
    .profile { display: grid; gap: 12px; border: 1px solid var(--border); border-radius: 12px; padding: 16px; }
    .profile img { width: 100%; border-radius: 8px; aspect-ratio: 1; object-fit: cover; }
    @container (min-width: 400px) {
      .profile { grid-template-columns: 120px 1fr; align-items: center; }
    }

    /* 2단 레이아웃 */
    .layout { display: grid; gap: var(--space); padding-block: var(--space); }
    @media (min-width: 900px) {
      .layout { grid-template-columns: 1fr 300px; }
    }

    /* 반응형 표 */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; min-width: 520px; }
    th, td { border: 1px solid var(--border); padding: 10px; text-align: left; }
    thead th { background: var(--surface); }

    /* 터치 기기에서 버튼을 크게 */
    .btn { display: inline-block; padding: 8px 16px; background: var(--brand); color: #fff; border-radius: 6px; text-decoration: none; }
    @media (pointer: coarse) {
      .btn { padding: 12px 24px; min-height: 44px; }
    }

    /* 마우스가 있을 때만 hover 효과 */
    @media (hover: hover) {
      .card { transition: transform 0.2s; }
      .card:hover { transform: translateY(-4px); }
    }

    /* 동작 줄이기 설정 존중 */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
      }
    }

    /* 모바일 메뉴 */
    @media (max-width: 768px) {
      .menu-btn { display: block; }
      .menu {
        display: none;
        flex-direction: column;
        gap: 0;
        width: 100%;
        border-top: 1px solid rgb(255 255 255 / 25%);
      }
      .menu-toggle:checked ~ .menu { display: flex; }
    }

    /* 인쇄용 */
    @media print {
      .site-header, .btn { display: none; }
      body { background: #fff; color: #000; font-size: 11pt; }
      a[href^="http"]::after { content: " (" attr(href) ")"; font-size: 9pt; }
      table { break-inside: avoid; }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <div class="logo">반응형 실습</div>
      <input type="checkbox" id="menu-toggle" class="menu-toggle">
      <label for="menu-toggle" class="menu-btn">메뉴</label>
      <ul class="menu">
        <li><a href="#">홈</a></li>
        <li><a href="#">기능</a></li>
        <li><a href="#">요금</a></li>
        <li><a href="#">문의</a></li>
      </ul>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <h1>하나의 코드로 모든 화면에 대응합니다</h1>
      <p>브라우저 창의 너비를 바꿔 가며 배치가 어떻게 달라지는지 확인해 보시기 바랍니다.</p>
      <p><a class="btn" href="#">시작하기</a></p>
    </section>

    <section class="cards">
      <div class="card"><h3>미디어 쿼리 없음</h3><p>auto-fit 과 minmax 로만 만든 격자입니다.</p></div>
      <div class="card"><h3>유연한 여백</h3><p>clamp 로 화면 크기에 따라 여백이 변합니다.</p></div>
      <div class="card"><h3>다크 모드</h3><p>운영체제 설정을 따라 색이 바뀝니다.</p></div>
    </section>

    <div class="layout">
      <div class="main-area">
        <h2>본문 영역</h2>
        <div class="profile">
          <img src="https://picsum.photos/200" alt="">
          <div>
            <h3 style="margin-top:0;">컨테이너 쿼리</h3>
            <p>이 카드는 부모 너비가 400px 이상이면 가로 배치로 바뀝니다. 화면 크기가 아니라 부모 크기가 기준입니다.</p>
          </div>
        </div>

        <h2>반응형 표</h2>
        <div class="table-wrap">
          <table>
            <thead>
              <tr><th>과정</th><th>기간</th><th>수강료</th><th>정원</th></tr>
            </thead>
            <tbody>
              <tr><td>HTML 기초</td><td>4주</td><td>200,000원</td><td>20명</td></tr>
              <tr><td>CSS 심화</td><td>6주</td><td>300,000원</td><td>15명</td></tr>
            </tbody>
          </table>
        </div>
      </div>

      <aside class="sidebar-area">
        <h2>사이드바</h2>
        <div class="profile">
          <img src="https://picsum.photos/201" alt="">
          <div>
            <h3 style="margin-top:0;">같은 컴포넌트</h3>
            <p>좁은 사이드바에서는 세로로 쌓입니다.</p>
          </div>
        </div>
      </aside>
    </div>
  </main>
</body>
</html>
```

## 자주 하는 실수

1. **뷰포트 메타 태그를 빠뜨립니다.** 모바일에서 페이지 전체가 축소되어 표시됩니다.
2. **`user-scalable=no` 를 지정합니다.** 사용자가 확대할 수 없게 되어 접근성을 해칩니다.
3. **`max-width` 와 `min-width` 의 경계값이 겹칩니다.** 정확히 그 너비에서 두 규칙이 모두 적용됩니다.
4. **브레이크포인트를 지나치게 많이 만듭니다.** 관리 부담이 커집니다. 내용이 무너지는 지점에만 두시기 바랍니다.
5. **기기 이름으로 브레이크포인트를 정합니다.** 기기의 화면 크기는 계속 바뀝니다. 내용을 기준으로 정하시기 바랍니다.
6. **`100vw` 를 써서 가로 스크롤이 생깁니다.** 스크롤바 너비가 포함되기 때문입니다. `100%` 를 쓰시기 바랍니다.
7. **터치 기기에서 `:hover` 스타일이 남습니다.** `@media (hover: hover)` 안에 넣으시기 바랍니다.
8. **원본 이미지를 그대로 제공하고 CSS 로만 축소합니다.** 모바일에서 큰 파일을 그대로 내려받게 됩니다.
9. **개발자 도구의 반응형 모드만 확인하고 실제 기기에서 확인하지 않습니다.** 터치 동작과 실제 글자 크기는 기기에서 확인해야 합니다.

## 연습 과제

1. 뷰포트 메타 태그를 지운 상태와 넣은 상태를 개발자 도구의 모바일 모드에서 비교하시기 바랍니다.
2. 모바일 우선 방식으로 3열 카드 목록을 만드시기 바랍니다. 768px 이상에서 2열, 1024px 이상에서 3열이 되게 합니다.
3. 위 2번과 같은 결과를 `repeat(auto-fit, minmax(260px, 1fr))` 만으로 구현하고 코드 길이를 비교하시기 바랍니다.
4. `clamp()` 로 제목 크기와 구역 여백을 지정한 뒤 창 너비를 바꿔 가며 변화를 관찰하시기 바랍니다.
5. `prefers-color-scheme: dark` 로 다크 모드를 구현하고, 운영체제 설정을 바꿔 실제로 반영되는지 확인하시기 바랍니다.
6. 컨테이너 쿼리로 같은 카드 컴포넌트가 본문과 사이드바에서 다르게 배치되게 만드시기 바랍니다.
7. 체크박스만으로 접히는 모바일 메뉴를 만드시기 바랍니다.
8. 인쇄용 스타일을 작성하고 브라우저의 인쇄 미리보기(Ctrl+P)로 결과를 확인하시기 바랍니다.

## 관련 페이지

- [12. 단위와 색상](12-CSS-Units-and-Colors)
- [19. Flexbox](19-CSS-Flexbox)
- [20. Grid](20-CSS-Grid)
