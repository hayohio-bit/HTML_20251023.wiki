# 19. Flexbox

Flexbox 는 Flexible Box Layout 의 줄임말로, 요소를 한 방향으로 배치하는 1차원 레이아웃 방식입니다. 가로 메뉴, 카드 목록, 헤더의 좌우 배치처럼 실무에서 가장 자주 쓰이는 레이아웃 도구입니다.

## 기본 개념

Flexbox 를 쓰려면 부모에 `display: flex` 를 지정합니다. 그 순간부터 부모는 **flex 컨테이너**가 되고 직계 자식들은 **flex 아이템**이 됩니다.

```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container {
  display: flex;
}
```

`display: flex` 를 지정하면 다음 변화가 즉시 일어납니다. 아이템들이 가로로 나란히 배치됩니다. 아이템의 높이가 컨테이너의 높이에 맞춰 늘어납니다. 아이템의 `float` 와 `vertical-align` 이 무시됩니다. 아이템이 블록 요소든 인라인 요소든 관계없이 `width` 와 `height` 를 지정할 수 있습니다.

`display: inline-flex` 를 쓰면 컨테이너 자체가 인라인으로 배치되면서 안쪽은 flex 로 동작합니다.

## 두 개의 축

Flexbox 를 이해하는 핵심은 두 개의 축입니다.

- **주축(main axis)**: 아이템이 나열되는 방향입니다. `flex-direction` 으로 정합니다.
- **교차축(cross axis)**: 주축과 직각인 방향입니다.

`flex-direction: row` 일 때 주축은 가로, 교차축은 세로입니다. `flex-direction: column` 일 때는 반대로 주축이 세로, 교차축이 가로가 됩니다.

**정렬 속성은 축 이름을 기준으로 동작하므로 방향에 따라 결과가 달라집니다.** 이 점이 처음 배울 때 가장 혼란스러운 부분입니다.

| 속성 | 정렬하는 축 |
| --- | --- |
| `justify-content` | 주축 |
| `align-items` | 교차축 |
| `align-content` | 교차축(여러 줄일 때) |

## 컨테이너 속성

### `flex-direction`

주축의 방향을 정합니다.

```css
flex-direction: row;             /* 왼쪽에서 오른쪽. 기본값 */
flex-direction: row-reverse;     /* 오른쪽에서 왼쪽 */
flex-direction: column;          /* 위에서 아래 */
flex-direction: column-reverse;  /* 아래에서 위 */
```

`reverse` 값을 쓰면 시각적 순서만 바뀌고 HTML 의 순서는 그대로입니다. 키보드로 Tab 이동하는 순서는 HTML 순서를 따르므로, 보이는 순서와 이동 순서가 어긋나 사용자가 혼란을 겪을 수 있습니다. 시각적 순서가 곧 논리적 순서여야 한다면 HTML 자체를 바꾸는 편이 맞습니다.

### `flex-wrap`

아이템이 한 줄에 다 들어가지 않을 때의 처리를 정합니다.

```css
flex-wrap: nowrap;        /* 줄바꿈 없음. 아이템이 줄어듭니다. 기본값 */
flex-wrap: wrap;          /* 넘치면 다음 줄로 */
flex-wrap: wrap-reverse;  /* 다음 줄이 위쪽에 생깁니다 */
```

기본값이 `nowrap` 이므로 아이템이 많아지면 각 아이템이 지정한 너비보다 작게 찌그러집니다. 카드 목록처럼 줄바꿈이 필요한 경우에는 반드시 `wrap` 을 지정해야 합니다.

### `flex-flow`

`flex-direction` 과 `flex-wrap` 의 단축 속성입니다.

```css
flex-flow: row wrap;
```

### `justify-content`

**주축** 방향의 정렬입니다.

```css
justify-content: flex-start;     /* 시작점에 모읍니다. 기본값 */
justify-content: flex-end;       /* 끝점에 모읍니다 */
justify-content: center;         /* 가운데에 모읍니다 */
justify-content: space-between;  /* 양 끝에 붙이고 사이를 균등하게 */
justify-content: space-around;   /* 각 아이템 좌우에 같은 여백. 사이 여백이 두 배가 됩니다 */
justify-content: space-evenly;   /* 모든 간격을 완전히 균등하게 */
```

`space-between` 은 헤더에서 로고를 왼쪽에, 메뉴를 오른쪽에 배치할 때 자주 쓰입니다.

`space-around` 와 `space-evenly` 의 차이는 다음과 같습니다. `space-around` 는 각 아이템의 좌우에 같은 크기의 여백을 주므로 아이템 사이에는 여백이 두 번 겹쳐 양 끝의 두 배가 됩니다. `space-evenly` 는 양 끝과 사이의 간격을 모두 같게 만듭니다.

### `align-items`

**교차축** 방향의 정렬입니다.

```css
align-items: stretch;      /* 교차축 방향으로 늘립니다. 기본값 */
align-items: flex-start;   /* 교차축 시작점 */
align-items: flex-end;     /* 교차축 끝점 */
align-items: center;       /* 교차축 가운데 */
align-items: baseline;     /* 글자의 기준선에 맞춥니다 */
```

기본값이 `stretch` 이므로 아무 설정도 하지 않으면 아이템의 높이가 가장 높은 아이템에 맞춰 늘어납니다. 카드 목록에서 각 카드의 높이가 자동으로 같아지는 이유입니다.

높이를 늘리고 싶지 않다면 `align-items: flex-start` 를 지정하거나 아이템에 `height` 를 명시하시기 바랍니다.

### 가운데 정렬

가로세로 모두 가운데에 놓는 방법은 다음 두 줄입니다.

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Grid 를 쓰면 한 줄로도 가능합니다.

```css
.center { display: grid; place-items: center; }
```

### `align-content`

여러 줄일 때 **줄 전체**의 교차축 정렬입니다. `flex-wrap: wrap` 이 지정되어 있고 줄이 두 개 이상일 때만 동작합니다.

```css
align-content: stretch;        /* 기본값 */
align-content: flex-start;
align-content: flex-end;
align-content: center;
align-content: space-between;
align-content: space-around;
align-content: space-evenly;
```

`align-items` 는 각 줄 안에서 아이템을 정렬하고, `align-content` 는 줄 자체를 정렬합니다.

### `gap`

아이템 사이의 간격을 지정합니다.

```css
gap: 16px;              /* 행과 열 모두 */
gap: 16px 24px;         /* 행 간격, 열 간격 */
row-gap: 16px;
column-gap: 24px;
```

`margin` 으로 간격을 만들면 양 끝에도 여백이 생겨 상쇄 처리가 필요했습니다. `gap` 은 아이템 **사이에만** 간격을 넣으므로 그런 처리가 필요 없습니다. Flexbox 를 쓸 때는 `gap` 을 우선 고려하시기 바랍니다.

## 아이템 속성

### `flex-grow`

남은 공간을 나눠 가지는 비율입니다. 기본값은 0 이며, 이 상태에서는 남은 공간이 있어도 늘어나지 않습니다.

```css
.item-a { flex-grow: 1; }
.item-b { flex-grow: 2; }   /* a 의 두 배만큼 더 늘어납니다 */
```

주의할 점은 `flex-grow` 가 **최종 너비의 비율이 아니라 남은 공간을 나누는 비율**이라는 것입니다. 각 아이템의 기본 너비가 다르면 최종 너비도 2배가 되지 않습니다.

### `flex-shrink`

공간이 부족할 때 줄어드는 비율입니다. 기본값은 1 이며, 이 값 때문에 아이템이 예상보다 작아지는 경우가 많습니다.

```css
.logo { flex-shrink: 0; }   /* 줄어들지 않게 고정합니다 */
```

`width` 를 지정했는데도 아이템이 작아진다면 `flex-shrink: 0` 을 지정하시기 바랍니다.

### `flex-basis`

주축 방향의 기본 크기입니다. 늘어나거나 줄어들기 전의 출발점입니다.

```css
flex-basis: auto;    /* width 값을 사용합니다. 기본값 */
flex-basis: 200px;
flex-basis: 30%;
flex-basis: 0;       /* 내용 크기를 무시하고 0 에서 시작합니다 */
```

`flex-direction: row` 일 때는 너비를, `column` 일 때는 높이를 의미합니다.

`flex-basis` 와 `width` 가 함께 지정되면 `flex-basis` 가 우선합니다.

### `flex` 단축 속성

```css
/* flex: grow shrink basis */
flex: 0 1 auto;    /* 기본값 */
flex: 1;           /* flex: 1 1 0% 과 같습니다 */
flex: auto;        /* flex: 1 1 auto 와 같습니다 */
flex: none;        /* flex: 0 0 auto 와 같습니다 */
flex: 0 0 200px;   /* 200px 로 고정합니다 */
```

**개별 속성보다 `flex` 단축 속성을 쓰는 편이 권장됩니다.** 지정하지 않은 값이 명확한 기본값으로 설정되기 때문입니다.

`flex: 1` 과 `flex: auto` 의 차이는 `flex-basis` 에 있습니다.

| 표기 | `flex-basis` | 결과 |
| --- | --- | --- |
| `flex: 1` | `0%` | 내용 길이와 무관하게 모든 아이템의 너비가 같아집니다 |
| `flex: auto` | `auto` | 내용이 긴 아이템이 더 넓어집니다 |

균등 분할이 목적이라면 `flex: 1` 을 쓰시기 바랍니다.

### `align-self`

특정 아이템만 교차축 정렬을 다르게 지정합니다.

```css
.special { align-self: flex-end; }
```

값은 `align-items` 와 같으며 `auto`(기본값, 컨테이너의 설정을 따름)가 추가됩니다.

### `order`

시각적 순서를 바꿉니다. 기본값은 0 이며 작은 값이 앞에 옵니다. 음수도 지정할 수 있습니다.

```css
.first { order: -1; }   /* 맨 앞으로 */
.last  { order: 1; }    /* 맨 뒤로 */
```

`flex-direction: reverse` 와 마찬가지로 HTML 순서는 바뀌지 않으므로 키보드 이동 순서와 어긋납니다. 반응형에서 모바일 배치를 바꿀 때 제한적으로 사용하시기 바랍니다.

### 자동 마진

`margin: auto` 는 Flexbox 에서 남은 공간을 흡수합니다. 특정 아이템만 반대쪽으로 밀어낼 때 유용합니다.

```css
/* 마지막 항목만 오른쪽 끝으로 보냅니다 */
.menu .last { margin-left: auto; }
```

`justify-content: space-between` 은 모든 간격에 영향을 주지만, `margin-left: auto` 는 그 아이템 앞에서만 공간을 밀어내므로 더 정밀하게 제어할 수 있습니다.

## 자주 쓰이는 패턴

### 헤더: 로고 왼쪽, 메뉴 오른쪽

```css
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  height: 60px;
}
```

### 가로 메뉴

```css
.nav {
  display: flex;
  gap: 24px;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

### 카드 목록: 줄바꿈되는 균등 분할

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 280px;   /* 최소 280px, 남는 공간은 나눠 가집니다 */
}
```

`flex: 1 1 280px` 는 화면이 넓으면 여러 개가 한 줄에, 좁으면 하나씩 배치되는 반응형 레이아웃을 미디어 쿼리 없이 만듭니다.

### 화면 하단에 고정되는 바닥글

내용이 짧아도 바닥글이 화면 아래에 붙게 만듭니다.

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  margin: 0;
}

main { flex: 1; }   /* 남은 공간을 모두 차지합니다 */
```

### 사이드바 + 본문

```css
.layout { display: flex; gap: 24px; }
.sidebar { flex: 0 0 240px; }   /* 240px 고정 */
.content { flex: 1; }           /* 나머지 전부 */
```

### 미디어 객체: 아이콘 + 글

```css
.media { display: flex; gap: 12px; align-items: flex-start; }
.media__icon { flex-shrink: 0; }   /* 아이콘이 찌그러지지 않게 합니다 */
.media__body { flex: 1; }
```

## `min-width: auto` 문제

Flexbox 아이템은 기본적으로 내용보다 작아지지 않습니다. `min-width` 의 기본값이 `auto` 이기 때문입니다.

긴 글이나 이미지가 들어 있는 아이템이 컨테이너를 넘쳐 가로 스크롤이 생긴다면 이 성질이 원인입니다.

```css
.item {
  min-width: 0;      /* row 방향일 때 */
  overflow: hidden;  /* 필요하면 함께 지정합니다 */
}

/* column 방향일 때는 min-height 를 지정합니다 */
.item { min-height: 0; }
```

말줄임표를 적용했는데 동작하지 않는 경우도 대부분 이 문제입니다.

```css
.flex-item {
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Flexbox 실습</title>
  <style>
    * { box-sizing: border-box; }
    body {
      font-family: "Noto Sans KR", sans-serif;
      line-height: 1.7;
      margin: 0;
      /* 바닥글을 화면 아래에 붙입니다 */
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    /* 헤더: 좌우 배치 */
    .site-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 60px;
      padding: 0 24px;
      background: #1a4f8a;
      color: #fff;
    }
    .logo { font-weight: 700; font-size: 1.125rem; }
    .nav {
      display: flex;
      gap: 20px;
      list-style: none;
      margin: 0;
      padding: 0;
    }
    .nav a { color: #fff; text-decoration: none; padding: 8px 4px; display: block; }
    .nav .login { margin-left: 16px; }

    /* 본문이 남은 공간을 채웁니다 */
    main { flex: 1; }

    .container { max-width: 900px; margin-inline: auto; padding: 24px 20px 60px; }
    h2 { margin-top: 44px; }

    /* 사이드바 + 본문 */
    .layout { display: flex; gap: 24px; }
    .sidebar { flex: 0 0 220px; background: #f1f5f9; padding: 16px; border-radius: 8px; }
    .content { flex: 1; min-width: 0; background: #fafafa; padding: 16px; border-radius: 8px; }

    /* 반응형 카드 목록 */
    .cards { display: flex; flex-wrap: wrap; gap: 16px; }
    .card {
      flex: 1 1 260px;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      padding: 16px;
      display: flex;
      flex-direction: column;
    }
    .card h3 { margin: 0 0 8px; }
    .card p { flex: 1; margin: 0 0 12px; }   /* 버튼을 카드 아래에 고정합니다 */
    .card .btn {
      align-self: flex-start;
      padding: 8px 16px;
      background: #1a4f8a;
      color: #fff;
      border-radius: 6px;
      text-decoration: none;
      font-size: 14px;
    }

    /* 미디어 객체 */
    .media { display: flex; gap: 12px; align-items: flex-start; margin-bottom: 12px; }
    .media__icon {
      flex-shrink: 0;   /* 원이 찌그러지지 않게 합니다 */
      width: 44px; height: 44px;
      border-radius: 50%;
      background: #dbeafe;
      display: grid;
      place-items: center;
      font-weight: 700;
      color: #1a4f8a;
    }
    .media__body { flex: 1; min-width: 0; }
    .media__title {
      margin: 0;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;   /* min-width: 0 이 있어야 동작합니다 */
    }

    /* justify-content 비교 */
    .demo-row {
      display: flex;
      background: #f1f5f9;
      margin-bottom: 8px;
      padding: 8px;
      border-radius: 6px;
    }
    .demo-row > div {
      background: #93c5fd;
      padding: 8px 14px;
      border-radius: 4px;
    }
    .jc-start   { justify-content: flex-start; }
    .jc-center  { justify-content: center; }
    .jc-between { justify-content: space-between; }
    .jc-around  { justify-content: space-around; }
    .jc-evenly  { justify-content: space-evenly; }

    /* 바닥글 */
    .site-footer {
      background: #e2e8f0;
      padding: 20px 24px;
      text-align: center;
    }

    @media (max-width: 720px) {
      .layout { flex-direction: column; }
      .sidebar { flex: 1 1 auto; }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="logo">Flexbox 학습</div>
    <ul class="nav">
      <li><a href="#">홈</a></li>
      <li><a href="#">문서</a></li>
      <li><a href="#">예제</a></li>
      <li class="login"><a href="#">로그인</a></li>
    </ul>
  </header>

  <main>
    <div class="container">
      <h2>사이드바 레이아웃</h2>
      <div class="layout">
        <aside class="sidebar">
          <h3>목차</h3>
          <p>flex: 0 0 220px 로 너비를 고정했습니다.</p>
        </aside>
        <div class="content">
          <h3>본문</h3>
          <p>flex: 1 로 남은 공간을 모두 차지합니다. 화면이 좁아지면 세로로 쌓입니다.</p>
        </div>
      </div>

      <h2>반응형 카드 목록</h2>
      <div class="cards">
        <div class="card">
          <h3>첫 번째 카드</h3>
          <p>내용이 짧습니다.</p>
          <a class="btn" href="#">자세히</a>
        </div>
        <div class="card">
          <h3>두 번째 카드</h3>
          <p>내용의 길이가 서로 달라도 카드의 높이가 같아지고, 버튼은 아래에 정렬됩니다. 이는 카드 자체를 세로 방향 flex 컨테이너로 만들고 본문에 flex: 1 을 준 결과입니다.</p>
          <a class="btn" href="#">자세히</a>
        </div>
        <div class="card">
          <h3>세 번째 카드</h3>
          <p>flex: 1 1 260px 이므로 화면 폭에 따라 한 줄에 놓이는 개수가 달라집니다.</p>
          <a class="btn" href="#">자세히</a>
        </div>
      </div>

      <h2>미디어 객체</h2>
      <div class="media">
        <div class="media__icon">김</div>
        <div class="media__body">
          <h4 class="media__title">제목이 아주 길어지면 말줄임표로 잘립니다. 이 문장은 상자를 넘길 만큼 깁니다.</h4>
          <p>flex-shrink: 0 으로 아이콘이 찌그러지지 않게 했습니다.</p>
        </div>
      </div>

      <h2>justify-content 비교</h2>
      <div class="demo-row jc-start"><div>1</div><div>2</div><div>3</div></div>
      <div class="demo-row jc-center"><div>1</div><div>2</div><div>3</div></div>
      <div class="demo-row jc-between"><div>1</div><div>2</div><div>3</div></div>
      <div class="demo-row jc-around"><div>1</div><div>2</div><div>3</div></div>
      <div class="demo-row jc-evenly"><div>1</div><div>2</div><div>3</div></div>
    </div>
  </main>

  <footer class="site-footer">
    내용이 짧아도 바닥글이 화면 아래에 붙습니다.
  </footer>
</body>
</html>
```

## 자주 하는 실수

1. **`flex-wrap: wrap` 을 빠뜨립니다.** 기본값이 `nowrap` 이므로 아이템이 줄바꿈되지 않고 찌그러집니다.
2. **`justify-content` 와 `align-items` 를 혼동합니다.** 주축과 교차축이 `flex-direction` 에 따라 바뀐다는 점을 기억하시기 바랍니다.
3. **`flex-direction: column` 에서 `justify-content: center` 로 가로 가운데 정렬을 시도합니다.** 이 경우 주축이 세로이므로 세로 가운데가 됩니다. 가로 가운데는 `align-items: center` 입니다.
4. **`flex-shrink` 의 기본값이 1 이라는 사실을 잊습니다.** `width` 를 지정해도 공간이 부족하면 줄어듭니다.
5. **`min-width: 0` 을 지정하지 않아 아이템이 넘칩니다.** 말줄임표가 동작하지 않는 원인이기도 합니다.
6. **`flex: 1` 과 `flex: auto` 의 차이를 모릅니다.** 균등 분할에는 `flex: 1` 을 쓰시기 바랍니다.
7. **`gap` 대신 `margin` 으로 간격을 만듭니다.** 양 끝의 여백을 상쇄해야 하는 번거로움이 생깁니다.
8. **`order` 와 `reverse` 를 남용합니다.** 화면에 보이는 순서와 키보드 이동 순서가 어긋납니다.
9. **2차원 배치에 Flexbox 를 사용합니다.** 행과 열을 동시에 맞춰야 한다면 Grid 가 적합합니다.

## 연습 과제

1. `display: flex` 만 지정한 컨테이너를 만들고, 아이템의 높이가 어떻게 되는지 확인하시기 바랍니다. `align-items: flex-start` 를 추가해 차이를 비교합니다.
2. `justify-content` 의 여섯 가지 값을 각각 적용해 결과를 눈으로 비교하시기 바랍니다.
3. `flex-direction: column` 으로 바꾼 뒤 `justify-content` 와 `align-items` 의 효과가 어떻게 뒤바뀌는지 확인하시기 바랍니다.
4. 세 개의 아이템에 `flex: 1`, `flex: 2`, `flex: 1` 을 지정하고 실제 너비 비율을 측정하시기 바랍니다. 그 다음 각 아이템의 내용 길이를 크게 다르게 만들고 `flex: auto` 로 바꿔 결과를 비교합니다.
5. 카드 목록을 `flex: 1 1 260px` 로 만들고 브라우저 창 너비를 바꿔 가며 한 줄에 놓이는 개수를 관찰하시기 바랍니다.
6. 카드 안의 버튼이 항상 카드 아래쪽에 정렬되도록 만드시기 바랍니다.
7. 긴 제목이 들어 있는 flex 아이템에 말줄임표를 적용하고, `min-width: 0` 을 지웠을 때 어떻게 되는지 확인하시기 바랍니다.
8. 메뉴에서 마지막 항목만 `margin-left: auto` 로 오른쪽 끝에 붙이시기 바랍니다.

## 관련 페이지

- [16. display 와 요소의 흐름](16-CSS-Display-and-Flow)
- [20. Grid](20-CSS-Grid)
- [21. 반응형 웹과 미디어 쿼리](21-CSS-Responsive-Web)
