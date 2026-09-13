# 20. Grid

Grid 는 행과 열을 동시에 다루는 2차원 레이아웃 방식입니다. 페이지 전체의 골격을 잡거나, 행과 열이 모두 정렬되어야 하는 격자 배치에 적합합니다.

## Flexbox 와의 구분

| 항목 | Flexbox | Grid |
| --- | --- | --- |
| 차원 | 1차원(한 방향) | 2차원(행과 열) |
| 크기 결정 | 내용에 따라 유연하게 | 격자를 먼저 정하고 배치 |
| 적합한 경우 | 메뉴, 버튼 묶음, 카드 한 줄 | 페이지 골격, 갤러리, 대시보드 |

두 방식은 경쟁 관계가 아니라 함께 씁니다. 페이지 전체를 Grid 로 나누고 각 영역 안의 요소를 Flexbox 로 배치하는 방식이 일반적입니다.

## 기본 개념

```html
<div class="grid">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 16px;
}
```

`display: grid` 를 지정하면 부모는 **grid 컨테이너**, 직계 자식은 **grid 아이템**이 됩니다.

용어를 정리하면 다음과 같습니다.

- **트랙(track)**: 하나의 행 또는 열입니다.
- **셀(cell)**: 행과 열이 만나는 한 칸입니다.
- **영역(area)**: 여러 셀을 묶은 사각형 구역입니다.
- **선(line)**: 트랙과 트랙의 경계입니다. 1번부터 번호가 매겨집니다.

## 트랙 정의

### `grid-template-columns` 와 `grid-template-rows`

```css
/* 고정 너비 3열 */
grid-template-columns: 200px 200px 200px;

/* 비율로 분할 */
grid-template-columns: 1fr 2fr 1fr;

/* 혼합 */
grid-template-columns: 240px 1fr;

/* 백분율 */
grid-template-columns: 25% 25% 50%;

/* 행 정의 */
grid-template-rows: 80px 1fr 60px;
```

### `fr` 단위

fraction 의 줄임말로, 남은 공간을 나누는 비율을 나타냅니다. Grid 에서만 사용할 수 있습니다.

```css
grid-template-columns: 1fr 2fr 1fr;
```

전체를 4등분해 1:2:1 로 나눕니다. `gap` 이 있으면 간격을 먼저 뺀 뒤 남은 공간을 나눕니다. 따라서 `%` 와 달리 `gap` 때문에 전체를 넘치는 일이 없습니다.

```css
/* % 를 쓰면 gap 만큼 넘칩니다 */
grid-template-columns: 50% 50%;
gap: 20px;   /* 합계가 100% + 20px 이 됩니다 */

/* fr 은 gap 을 고려합니다 */
grid-template-columns: 1fr 1fr;
gap: 20px;   /* 정상적으로 들어맞습니다 */
```

### `repeat()`

같은 값을 반복할 때 사용합니다.

```css
grid-template-columns: repeat(3, 1fr);            /* 1fr 1fr 1fr */
grid-template-columns: repeat(4, 200px);
grid-template-columns: repeat(2, 1fr 2fr);        /* 1fr 2fr 1fr 2fr */
grid-template-columns: 200px repeat(3, 1fr);
```

### `minmax()`

최솟값과 최댓값을 지정합니다.

```css
grid-template-columns: minmax(200px, 1fr) 3fr;
grid-template-rows: minmax(100px, auto);
```

첫 번째 열은 200px 아래로 줄어들지 않으면서, 공간이 남으면 늘어납니다.

### `auto-fit` 과 `auto-fill`

미디어 쿼리 없이 반응형 격자를 만드는 방법입니다.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 16px;
}
```

이 한 줄이 뜻하는 바는 다음과 같습니다. 각 열의 최소 너비는 240px 이고, 컨테이너 너비에 맞춰 들어갈 수 있는 만큼 열을 만들며, 남는 공간은 각 열이 나눠 가집니다. 화면이 넓으면 4열, 좁으면 2열, 더 좁으면 1열이 됩니다.

`auto-fit` 과 `auto-fill` 의 차이는 아이템이 부족할 때 나타납니다.

| 값 | 아이템이 부족할 때 |
| --- | --- |
| `auto-fill` | 빈 트랙을 그대로 유지합니다. 아이템은 원래 크기를 유지합니다 |
| `auto-fit` | 빈 트랙을 없앱니다. 아이템이 늘어나 공간을 채웁니다 |

아이템이 3개인데 5개가 들어갈 공간이 있다면, `auto-fill` 은 3개가 원래 크기로 왼쪽에 놓이고 오른쪽에 빈 공간이 남습니다. `auto-fit` 은 3개가 늘어나 전체를 채웁니다.

대부분의 경우 `auto-fit` 이 의도에 맞습니다.

### 트랙 크기 키워드

```css
grid-template-columns: auto 1fr auto;       /* 내용 크기 | 남은 공간 | 내용 크기 */
grid-template-columns: min-content 1fr;     /* 최대한 줄인 크기 */
grid-template-columns: max-content 1fr;     /* 줄바꿈 없는 크기 */
grid-template-columns: fit-content(300px) 1fr;   /* 내용 크기, 최대 300px */
```

## 간격

```css
gap: 16px;              /* 행과 열 모두 */
gap: 24px 16px;         /* 행 간격, 열 간격 */
row-gap: 24px;
column-gap: 16px;
```

`grid-gap` 은 예전 이름이며 현재는 `gap` 을 사용합니다.

## 아이템 배치

### 선 번호로 배치

격자의 선에는 1부터 번호가 매겨집니다. 끝에서부터 셀 때는 음수를 사용합니다. `-1` 이 마지막 선입니다.

```css
.item {
  grid-column-start: 1;
  grid-column-end: 3;
  grid-row-start: 1;
  grid-row-end: 2;
}

/* 단축 표기: 시작 / 끝 */
.item {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
}

/* span 으로 개수를 지정합니다 */
.item { grid-column: span 2; }        /* 2칸 차지 */
.item { grid-column: 2 / span 3; }    /* 2번 선에서 3칸 */

/* 전체 너비 차지 */
.full { grid-column: 1 / -1; }
```

`grid-column: 1 / 3` 은 "1번 선에서 시작해 3번 선에서 끝난다" 는 뜻이며, 결과적으로 2칸을 차지합니다. 칸의 개수가 아니라 선의 번호라는 점에 주의하시기 바랍니다.

### `grid-area` 단축 속성

```css
/* row-start / column-start / row-end / column-end */
.item { grid-area: 1 / 1 / 3 / 4; }
```

값의 순서가 직관적이지 않아 실수하기 쉽습니다. `grid-row` 와 `grid-column` 을 따로 쓰는 편이 읽기 쉽습니다.

### 이름으로 배치

가장 읽기 쉬운 방법입니다. 격자의 모양을 문자로 그립니다.

```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 60px 1fr 80px;
  grid-template-areas:
    "header  header"
    "sidebar content"
    "footer  footer";
  gap: 16px;
  min-height: 100vh;
}

.layout > header  { grid-area: header; }
.layout > aside   { grid-area: sidebar; }
.layout > main    { grid-area: content; }
.layout > footer  { grid-area: footer; }
```

작성 규칙은 다음과 같습니다. 각 줄이 하나의 행이고, 큰따옴표 안의 이름 하나가 하나의 셀입니다. 같은 이름을 이어 쓰면 그만큼 병합됩니다. 병합된 영역은 반드시 사각형이어야 하며, ㄱ 자 모양은 허용되지 않습니다. 빈 칸은 마침표로 표시합니다.

```css
grid-template-areas:
  "header header header"
  "sidebar main   ."
  "footer footer footer";
```

이 방식은 반응형 대응에서 특히 강력합니다. 미디어 쿼리에서 `grid-template-areas` 만 다시 그리면 배치가 통째로 바뀝니다.

```css
@media (max-width: 768px) {
  .layout {
    grid-template-columns: 1fr;
    grid-template-areas:
      "header"
      "content"
      "sidebar"
      "footer";
  }
}
```

HTML 의 순서를 바꾸지 않고 배치만 달라지므로 코드 관리가 쉬워집니다. 다만 시각적 순서와 키보드 이동 순서가 어긋날 수 있다는 점은 Flexbox 의 `order` 와 같으므로, 논리적 순서가 중요한 내용에는 주의하시기 바랍니다.

### 선에 이름 붙이기

```css
.grid {
  grid-template-columns: [full-start] 1fr [content-start] 800px [content-end] 1fr [full-end];
}

.wide { grid-column: full-start / full-end; }
.normal { grid-column: content-start / content-end; }
```

## 자동 배치

명시적으로 배치하지 않은 아이템은 브라우저가 순서대로 채웁니다.

### `grid-auto-flow`

```css
grid-auto-flow: row;         /* 행 방향으로 채웁니다. 기본값 */
grid-auto-flow: column;      /* 열 방향으로 채웁니다 */
grid-auto-flow: row dense;   /* 빈 칸이 생기면 뒤의 작은 아이템으로 메웁니다 */
```

`dense` 는 크기가 다른 아이템이 섞여 있을 때 빈 공간을 줄여 줍니다. 다만 시각적 순서가 HTML 순서와 달라집니다.

### `grid-auto-rows` 와 `grid-auto-columns`

정의한 트랙보다 아이템이 많아 자동으로 생기는 트랙의 크기를 지정합니다.

```css
.grid {
  grid-template-rows: 100px;      /* 첫 행만 정의 */
  grid-auto-rows: minmax(80px, auto);   /* 나머지 행의 크기 */
}
```

## 정렬

Grid 에서는 두 축의 정렬을 각각 지정할 수 있습니다. 이름 규칙은 다음과 같습니다. `justify-` 는 가로(인라인 축), `align-` 은 세로(블록 축)입니다. `-items` 는 모든 아이템, `-content` 는 격자 전체, `-self` 는 개별 아이템에 적용됩니다.

```css
/* 각 셀 안에서 아이템 정렬 */
justify-items: start | end | center | stretch;   /* 가로 */
align-items:   start | end | center | stretch;   /* 세로 */
place-items: center;                             /* 두 개의 단축 */

/* 격자 전체를 컨테이너 안에서 정렬. 격자가 컨테이너보다 작을 때만 의미가 있습니다 */
justify-content: start | end | center | space-between | space-around | space-evenly;
align-content:   start | end | center | space-between | space-around | space-evenly;
place-content: center;

/* 개별 아이템 */
.item {
  justify-self: end;
  align-self: center;
  place-self: center end;
}
```

`place-items: center` 는 가로세로 가운데 정렬을 한 줄로 처리하므로 널리 쓰입니다.

```css
.center { display: grid; place-items: center; min-height: 100vh; }
```

## 자주 쓰이는 패턴

### 페이지 골격

```css
.page {
  display: grid;
  grid-template-columns: 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}
```

머리말과 바닥글은 내용 크기만큼, 본문은 남은 공간을 모두 차지합니다.

### 반응형 갤러리

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 12px;
}
```

### 12열 시스템

```css
.row { display: grid; grid-template-columns: repeat(12, 1fr); gap: 20px; }
.col-4 { grid-column: span 4; }
.col-8 { grid-column: span 8; }
```

### 요소 겹치기

같은 셀에 여러 아이템을 배치하면 겹칩니다. `position: absolute` 없이 겹침을 구현할 수 있습니다.

```css
.hero {
  display: grid;
}
.hero > * {
  grid-area: 1 / 1;   /* 모두 같은 셀에 배치 */
}
.hero .caption {
  align-self: end;
  justify-self: start;
  z-index: 1;
}
```

### 본문 가운데 정렬과 전체 폭 요소

```css
.article {
  display: grid;
  grid-template-columns:
    [full-start] minmax(20px, 1fr)
    [content-start] min(720px, 100% - 40px) [content-end]
    minmax(20px, 1fr) [full-end];
}

.article > * { grid-column: content; }
.article > .full-bleed { grid-column: full; }
```

본문은 720px 로 제한되고, 특정 요소만 화면 전체 폭으로 넓힐 수 있습니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Grid 실습</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: "Noto Sans KR", sans-serif; line-height: 1.7; margin: 0; }

    /* 페이지 골격 */
    .layout {
      display: grid;
      grid-template-columns: 220px 1fr;
      grid-template-rows: 60px 1fr 70px;
      grid-template-areas:
        "header  header"
        "sidebar content"
        "footer  footer";
      min-height: 100vh;
      gap: 1px;
      background: #e2e8f0;   /* 간격이 선처럼 보입니다 */
    }

    .layout > * { background: #fff; padding: 16px; }

    .layout > header {
      grid-area: header;
      background: #1a4f8a;
      color: #fff;
      display: flex;
      align-items: center;
    }
    .layout > aside   { grid-area: sidebar; background: #f8fafc; }
    .layout > main    { grid-area: content; }
    .layout > footer  {
      grid-area: footer;
      background: #f1f5f9;
      display: grid;
      place-items: center;
    }

    h2 { margin-top: 36px; }
    h2:first-child { margin-top: 0; }

    /* 반응형 갤러리 */
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 12px;
    }
    .gallery img { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; border-radius: 8px; display: block; }

    /* 크기가 다른 타일 */
    .tiles {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-auto-rows: 90px;
      gap: 10px;
    }
    .tiles > div {
      background: #dbeafe;
      border-radius: 8px;
      display: grid;
      place-items: center;
      font-weight: 700;
      color: #1e3a8a;
    }
    .tile-wide { grid-column: span 2; }
    .tile-tall { grid-row: span 2; }
    .tile-big  { grid-column: span 2; grid-row: span 2; background: #bfdbfe; }

    /* 12열 시스템 */
    .row { display: grid; grid-template-columns: repeat(12, 1fr); gap: 12px; }
    .row > div { background: #dcfce7; padding: 12px; border-radius: 6px; text-align: center; }
    .col-3 { grid-column: span 3; }
    .col-4 { grid-column: span 4; }
    .col-6 { grid-column: span 6; }
    .col-12 { grid-column: 1 / -1; }

    /* 같은 셀에 겹쳐 배치 */
    .hero { display: grid; border-radius: 12px; overflow: hidden; }
    .hero > * { grid-area: 1 / 1; }
    .hero img { width: 100%; height: 240px; object-fit: cover; display: block; }
    .hero .caption {
      align-self: end;
      padding: 20px;
      color: #fff;
      background: linear-gradient(transparent, rgb(0 0 0 / 75%));
      width: 100%;
    }

    /* 폼 레이아웃 */
    .form-grid {
      display: grid;
      grid-template-columns: 120px 1fr;
      gap: 12px 16px;
      align-items: center;
      max-width: 520px;
    }
    .form-grid label { text-align: right; }
    .form-grid input, .form-grid textarea {
      width: 100%; padding: 8px; border: 1px solid #cbd5e1; border-radius: 6px;
    }
    .form-grid .full { grid-column: 1 / -1; }

    @media (max-width: 768px) {
      .layout {
        grid-template-columns: 1fr;
        grid-template-rows: 60px auto 1fr 70px;
        grid-template-areas:
          "header"
          "sidebar"
          "content"
          "footer";
      }
      .form-grid { grid-template-columns: 1fr; }
      .form-grid label { text-align: left; }
    }
  </style>
</head>
<body>
  <div class="layout">
    <header><strong>Grid 학습</strong></header>

    <aside>
      <h3>목차</h3>
      <p>grid-template-areas 로 배치했습니다.</p>
    </aside>

    <main>
      <h2>반응형 갤러리</h2>
      <div class="gallery">
        <img src="https://picsum.photos/id/10/400/300" alt="">
        <img src="https://picsum.photos/id/20/400/300" alt="">
        <img src="https://picsum.photos/id/30/400/300" alt="">
        <img src="https://picsum.photos/id/40/400/300" alt="">
        <img src="https://picsum.photos/id/50/400/300" alt="">
      </div>

      <h2>크기가 다른 타일</h2>
      <div class="tiles">
        <div class="tile-big">big</div>
        <div class="tile-wide">wide</div>
        <div>1</div>
        <div>2</div>
        <div class="tile-tall">tall</div>
        <div>3</div>
        <div>4</div>
        <div>5</div>
      </div>

      <h2>12열 시스템</h2>
      <div class="row">
        <div class="col-6">6</div>
        <div class="col-3">3</div>
        <div class="col-3">3</div>
        <div class="col-4">4</div>
        <div class="col-8">8</div>
        <div class="col-12">12</div>
      </div>

      <h2>같은 셀에 겹쳐 배치</h2>
      <div class="hero">
        <img src="https://picsum.photos/id/60/900/300" alt="">
        <div class="caption"><strong>position 없이 만든 겹침</strong></div>
      </div>

      <h2>폼 레이아웃</h2>
      <form class="form-grid">
        <label for="name">이름</label>
        <input id="name" type="text">

        <label for="email">이메일</label>
        <input id="email" type="email">

        <label for="msg">문의 내용</label>
        <textarea id="msg" rows="4"></textarea>

        <div class="full"><button type="submit">보내기</button></div>
      </form>
    </main>

    <footer>Grid 로 만든 페이지 골격입니다.</footer>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`grid-column: 1 / 3` 을 3칸으로 착각합니다.** 선 번호이므로 2칸입니다.
2. **`grid-template-areas` 로 사각형이 아닌 영역을 만들려 합니다.** ㄱ 자 모양은 허용되지 않으며, 전체 규칙이 무효가 됩니다.
3. **`grid-template-areas` 의 각 행에 셀 개수를 다르게 씁니다.** 모든 행의 셀 개수가 같아야 합니다.
4. **`%` 와 `gap` 을 함께 써서 격자가 넘칩니다.** `fr` 을 쓰시기 바랍니다.
5. **`auto-fit` 과 `auto-fill` 을 혼동합니다.** 아이템이 부족할 때 늘어나야 한다면 `auto-fit` 입니다.
6. **`justify-content` 와 `justify-items` 를 혼동합니다.** `-content` 는 격자 전체, `-items` 는 셀 안의 아이템입니다.
7. **1차원 배치에 Grid 를 씁니다.** 한 방향 배치라면 Flexbox 가 간단합니다.
8. **`grid-area` 의 값 순서를 틀립니다.** row-start / column-start / row-end / column-end 순입니다.

## 연습 과제

1. `grid-template-columns: repeat(3, 1fr)` 로 3열 격자를 만들고, `gap` 을 바꿔 가며 `fr` 이 간격을 어떻게 처리하는지 확인하시기 바랍니다.
2. 같은 격자를 `50% 50%` 와 `1fr 1fr` 로 각각 만들고 `gap: 20px` 을 적용해 넘침 여부를 비교하시기 바랍니다.
3. `grid-template-areas` 로 머리말, 사이드바, 본문, 바닥글 배치를 만들고, 미디어 쿼리에서 영역 문자만 바꿔 모바일 배치로 전환하시기 바랍니다.
4. `repeat(auto-fit, minmax(200px, 1fr))` 로 갤러리를 만들고 창 너비를 바꿔 열 개수의 변화를 관찰하시기 바랍니다. `auto-fill` 로 바꿔 아이템이 적을 때의 차이도 확인합니다.
5. 크기가 다른 타일을 섞어 배치한 뒤 `grid-auto-flow: row dense` 를 적용해 빈 칸이 어떻게 메워지는지 확인하시기 바랍니다.
6. 같은 셀에 이미지와 설명을 배치해 `position` 없이 겹침을 구현하시기 바랍니다.
7. 라벨과 입력란이 정렬된 폼을 Grid 로 만들고, 좁은 화면에서는 세로로 쌓이게 만드시기 바랍니다.
8. Chrome 개발자 도구에서 grid 컨테이너 옆의 grid 배지를 눌러 격자 선과 번호를 화면에 표시해 보시기 바랍니다.

## 관련 페이지

- [19. Flexbox](19-CSS-Flexbox)
- [21. 반응형 웹과 미디어 쿼리](21-CSS-Responsive-Web)
- [06. 시맨틱 구조](06-HTML-Semantic-Structure)
