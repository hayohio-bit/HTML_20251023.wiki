# 18. float 와 clear

`float` 는 요소를 좌우로 띄워 그 옆으로 다른 내용이 흐르게 만드는 속성입니다. 원래는 신문처럼 이미지 주변에 글을 흐르게 하는 용도로 만들어졌으나, Flexbox 와 Grid 가 없던 시절에는 전체 레이아웃을 짜는 데 사용되었습니다.

현재 새로 만드는 레이아웃에는 Flexbox 와 Grid 를 쓰는 편이 맞습니다. 다만 다음 두 가지 이유로 `float` 를 알아 둘 필요가 있습니다. 기존 프로젝트의 코드를 읽고 수정해야 하는 경우가 많고, 이미지 주변에 글을 흐르게 하는 원래 용도에서는 지금도 `float` 가 유일한 해법이기 때문입니다.

## `float` 의 동작

```css
float: left;    /* 왼쪽으로 띄웁니다 */
float: right;   /* 오른쪽으로 띄웁니다 */
float: none;    /* 기본값 */
```

`float` 된 요소는 다음과 같이 동작합니다.

1. 일반 흐름에서 **부분적으로** 벗어납니다. 블록 요소는 이 요소가 없는 것처럼 배치되지만, **인라인 내용(글자)은 이 요소를 피해 흐릅니다.**
2. 지정한 방향의 끝까지 이동합니다.
3. 자동으로 블록 성격을 가지게 됩니다. 인라인 요소에 `float` 를 적용해도 `width` 와 `height` 를 지정할 수 있습니다.
4. `width` 를 지정하지 않으면 내용 크기만큼 줄어듭니다.

`position: absolute` 와 다른 점이 여기에 있습니다. `absolute` 는 흐름에서 완전히 벗어나 글자도 그 아래를 지나가지만, `float` 는 글자가 피해 갑니다.

## 원래 용도: 이미지 주변 텍스트 흐름

```html
<p>
  <img src="photo.jpg" alt="사진" class="float-left">
  긴 본문이 이어집니다. 이미지 오른쪽으로 글이 흐르고,
  이미지 높이를 넘어서면 다시 전체 폭을 사용합니다.
</p>
```

```css
.float-left {
  float: left;
  width: 200px;
  margin: 0 16px 8px 0;
}
```

이 동작은 Flexbox 나 Grid 로 구현할 수 없습니다. 두 방식은 아이템을 각각 독립된 상자로 배치하므로 텍스트가 상자를 감싸며 흐르지 않기 때문입니다.

`shape-outside` 를 함께 쓰면 사각형이 아닌 모양을 따라 글이 흐르게 만들 수 있습니다.

```css
.float-circle {
  float: left;
  width: 180px;
  height: 180px;
  border-radius: 50%;
  shape-outside: circle(50%);
  margin: 0 16px 8px 0;
}
```

## 높이 붕괴 문제

`float` 된 자식만 있는 부모는 높이가 0 이 됩니다. `float` 요소가 일반 흐름에서 벗어나 있어 부모가 그 높이를 인식하지 못하기 때문입니다.

```html
<div class="parent">
  <div class="item">A</div>
  <div class="item">B</div>
</div>
<div class="next">다음 요소</div>
```

```css
.parent { background: #eee; }        /* 높이가 0 이라 배경이 보이지 않습니다 */
.item   { float: left; width: 100px; height: 100px; }
.next   { background: #fdd; }        /* .item 과 겹쳐 보입니다 */
```

이 현상을 높이 붕괴 또는 float 붕괴라고 합니다.

## `clear` 로 흐름 끊기

`clear` 는 `float` 된 요소 옆에 배치되는 것을 거부하고 아래로 내려가게 만듭니다.

```css
clear: left;    /* 왼쪽 float 아래로 */
clear: right;   /* 오른쪽 float 아래로 */
clear: both;    /* 양쪽 모두 아래로 */
clear: none;    /* 기본값 */
```

```html
<div class="parent">
  <div class="item">A</div>
  <div class="item">B</div>
  <div style="clear: both;"></div>   <!-- 빈 요소로 높이를 확보합니다 -->
</div>
```

의미 없는 빈 요소를 추가해야 하므로 HTML 이 지저분해집니다. 이 문제를 해결하기 위해 나온 방법이 clearfix 입니다.

## 높이 붕괴 해결 방법

### 1. `display: flow-root` (현재 권장)

새로운 블록 서식 문맥을 만들어 자식의 `float` 를 포함하게 합니다. 부작용이 없는 가장 깔끔한 방법입니다.

```css
.parent { display: flow-root; }
```

### 2. clearfix

`::after` 로 보이지 않는 요소를 만들어 `clear` 를 적용합니다. `flow-root` 가 보급되기 전에 널리 쓰였습니다.

```css
.clearfix::after {
  content: "";
  display: block;
  clear: both;
}
```

오래된 코드에서는 다음과 같은 확장된 형태를 볼 수 있습니다. `display: table` 은 마진 상쇄까지 함께 막기 위한 것이었습니다.

```css
.clearfix::before,
.clearfix::after {
  content: "";
  display: table;
}
.clearfix::after { clear: both; }
```

### 3. `overflow` 값 변경

```css
.parent { overflow: hidden; }   /* 또는 auto */
```

간단하지만 부작용이 있습니다. 자식이 부모 바깥으로 나가야 하는 경우(툴팁, 드롭다운 메뉴, 그림자)에 잘려 보입니다.

### 4. 부모도 `float` 시키기

부모에 `float` 를 지정하면 자식의 높이를 인식합니다. 다만 부모도 흐름에서 벗어나므로 문제가 위로 전파됩니다.

## `float` 로 만든 레이아웃

과거에 쓰이던 방식입니다. 기존 코드를 읽을 때 참고하시기 바랍니다.

### 2단 레이아웃

```css
.container { display: flow-root; }   /* 예전에는 clearfix 를 사용했습니다 */

.main {
  float: left;
  width: 70%;
}
.sidebar {
  float: right;
  width: 28%;
}
```

### 균등 분할 그리드

```css
.row { display: flow-root; margin: 0 -10px; }

.col-3 {
  float: left;
  width: 25%;
  padding: 0 10px;
  box-sizing: border-box;
}

/* 4개마다 줄을 바꿉니다 */
.col-3:nth-child(4n+1) { clear: left; }
```

`box-sizing: border-box` 가 없으면 `padding` 때문에 합계가 100% 를 넘어 줄이 바뀝니다.

바깥쪽 `margin: 0 -10px` 는 첫 열의 왼쪽과 마지막 열의 오른쪽에 생기는 여백을 상쇄하는 기법입니다.

### float 레이아웃의 한계

1. **높이를 맞출 수 없습니다.** 열마다 내용의 길이가 다르면 높이가 달라지고, 배경색을 넣으면 어긋난 모습이 그대로 드러납니다. 예전에는 가짜 열(faux column) 기법으로 부모 배경 이미지를 반복시켜 해결했습니다.
2. **세로 가운데 정렬이 어렵습니다.**
3. **순서를 바꿀 수 없습니다.** HTML 작성 순서를 그대로 따라야 합니다.
4. **간격 지정이 번거롭습니다.** `gap` 같은 속성이 없어 `margin` 과 음수 `margin` 을 조합해야 합니다.
5. **`clear` 처리를 빠뜨리면 레이아웃이 무너집니다.**

Flexbox 와 Grid 는 이 다섯 가지를 모두 해결합니다.

## Flexbox 와 비교

같은 2단 레이아웃을 두 방식으로 작성하면 다음과 같습니다.

```css
/* float 방식 */
.container { display: flow-root; }
.main    { float: left;  width: 70%; }
.sidebar { float: right; width: 28%; }

/* Flexbox 방식 */
.container { display: flex; gap: 2%; }
.main    { flex: 1; }
.sidebar { width: 28%; }
```

Flexbox 방식은 `clear` 처리가 필요 없고, 두 열의 높이가 자동으로 같아지며, `gap` 으로 간격을 명확하게 지정할 수 있습니다.

## `float` 를 지금도 쓰는 경우

1. **이미지 주변 텍스트 흐름**: 원래 용도이며 대체할 수단이 없습니다.
2. **`::first-letter` 를 이용한 첫 글자 강조**:

```css
p::first-letter {
  float: left;
  font-size: 3.5em;
  line-height: 0.85;
  margin: 0 8px 0 0;
  color: #1a4f8a;
}
```

3. **인쇄용 스타일**: 인쇄 매체에서는 Flexbox 와 Grid 의 동작이 브라우저마다 다를 수 있어 `float` 를 쓰는 경우가 있습니다.
4. **오래된 이메일 HTML**: 이메일 클라이언트는 최신 CSS 지원이 제한적입니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>float 실습</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: "Noto Sans KR", sans-serif; line-height: 1.8; padding: 24px; }
    .container { max-width: 760px; margin-inline: auto; }
    h2 { margin-top: 48px; clear: both; }

    /* 1. 원래 용도: 이미지 주변 텍스트 흐름 */
    .article-img {
      float: left;
      width: 180px;
      margin: 4px 20px 12px 0;
      border-radius: 8px;
    }

    /* 2. 원형 이미지를 따라 흐르는 텍스트 */
    .circle-img {
      float: right;
      width: 160px;
      height: 160px;
      border-radius: 50%;
      shape-outside: circle(50%);
      margin: 0 0 12px 20px;
      object-fit: cover;
    }

    /* 3. 첫 글자 강조 */
    .dropcap::first-letter {
      float: left;
      font-size: 3.4em;
      line-height: 0.85;
      margin: 4px 10px 0 0;
      color: #1a4f8a;
      font-weight: 700;
    }

    /* 4. 높이 붕괴 재현 */
    .collapsed {
      background: #fee2e2;
      border: 2px solid #ef4444;
    }
    .collapsed .item { float: left; width: 100px; height: 80px; background: #fca5a5; margin-right: 8px; }

    /* 5. flow-root 로 해결 */
    .fixed {
      background: #dcfce7;
      border: 2px solid #22c55e;
      display: flow-root;
    }
    .fixed .item { float: left; width: 100px; height: 80px; background: #86efac; margin-right: 8px; }

    /* 6. clearfix 방식 */
    .clearfix::after { content: ""; display: block; clear: both; }
    .cf-demo { background: #dbeafe; border: 2px solid #3b82f6; }
    .cf-demo .item { float: left; width: 100px; height: 80px; background: #93c5fd; margin-right: 8px; }

    /* 7. float 로 만든 2단 레이아웃 */
    .layout { display: flow-root; }
    .layout .main    { float: left;  width: 68%; background: #f1f5f9; padding: 16px; }
    .layout .sidebar { float: right; width: 30%; background: #e2e8f0; padding: 16px; }

    /* 8. 같은 레이아웃을 Flexbox 로 */
    .flex-layout { display: flex; gap: 2%; }
    .flex-layout .main    { flex: 1;     background: #f1f5f9; padding: 16px; }
    .flex-layout .sidebar { width: 30%;  background: #e2e8f0; padding: 16px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>float 실습</h1>

    <h2>1. 이미지 주변 텍스트 흐름</h2>
    <p>
      <img class="article-img" src="https://picsum.photos/360/240" alt="예시 사진">
      float 의 원래 용도입니다. 이미지 오른쪽으로 글이 흐르고, 이미지 높이를 넘어서면
      다시 전체 폭을 사용합니다. Flexbox 나 Grid 로는 이 동작을 구현할 수 없습니다.
      두 방식은 각 아이템을 독립된 상자로 배치하므로 글이 상자를 감싸며 흐르지 않기
      때문입니다. 신문이나 잡지 지면에서 흔히 볼 수 있는 배치입니다.
    </p>

    <h2>2. shape-outside</h2>
    <p>
      <img class="circle-img" src="https://picsum.photos/320/320" alt="원형 사진">
      shape-outside 를 지정하면 사각형이 아닌 모양을 따라 글이 흐릅니다. 원형 이미지의
      곡선을 따라 글자가 배치되므로 여백이 자연스러워집니다. 값으로는 circle, ellipse,
      polygon, inset 을 사용할 수 있고, 이미지의 투명 영역을 기준으로 삼는 url 도
      지정할 수 있습니다.
    </p>

    <h2>3. 첫 글자 강조</h2>
    <p class="dropcap">
      첫 글자를 크게 만들어 문단의 시작을 강조하는 방식입니다. ::first-letter 의사
      요소에 float 를 적용해 구현합니다. 인쇄물에서 오래 쓰여 온 표현이며 웹에서도
      같은 방식으로 만들 수 있습니다.
    </p>

    <h2>4. 높이 붕괴</h2>
    <div class="collapsed">
      <div class="item">A</div>
      <div class="item">B</div>
    </div>
    <p>부모의 붉은 테두리가 자식을 감싸지 못하고 납작하게 표시됩니다.</p>

    <h2>5. display: flow-root 로 해결</h2>
    <div class="fixed">
      <div class="item">A</div>
      <div class="item">B</div>
    </div>

    <h2>6. clearfix 로 해결</h2>
    <div class="cf-demo clearfix">
      <div class="item">A</div>
      <div class="item">B</div>
    </div>

    <h2>7. float 2단 레이아웃</h2>
    <div class="layout">
      <div class="main"><h3>본문</h3><p>내용이 짧습니다.</p></div>
      <div class="sidebar"><h3>사이드바</h3><p>내용이 조금 더 깁니다. 두 열의 높이가 서로 다릅니다.</p></div>
    </div>

    <h2>8. Flexbox 2단 레이아웃</h2>
    <div class="flex-layout">
      <div class="main"><h3>본문</h3><p>내용이 짧습니다.</p></div>
      <div class="sidebar"><h3>사이드바</h3><p>내용이 조금 더 깁니다. 두 열의 높이가 자동으로 같아집니다.</p></div>
    </div>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **높이 붕괴를 처리하지 않습니다.** 부모의 배경과 테두리가 사라지고 다음 요소가 겹쳐 보입니다.
2. **`overflow: hidden` 으로 해결하고 나서 드롭다운이 잘립니다.** `display: flow-root` 를 쓰시기 바랍니다.
3. **`box-sizing: border-box` 없이 `%` 너비에 `padding` 을 넣습니다.** 합계가 100% 를 넘어 줄이 바뀝니다.
4. **`float` 요소에 `width` 를 지정하지 않습니다.** 내용 크기만큼 줄어들어 의도한 배치가 나오지 않습니다.
5. **`clear` 를 적용해야 할 요소를 놓칩니다.** 여러 줄로 배치할 때 항목의 높이가 다르면 다음 줄이 어긋나 걸립니다.
6. **새 레이아웃을 `float` 로 짭니다.** Flexbox 나 Grid 가 모든 면에서 낫습니다.

## 연습 과제

1. 문단 안에 이미지를 넣고 `float: left` 를 적용해 글이 어떻게 흐르는지 확인하시기 바랍니다. `position: absolute` 로 바꿔 차이를 비교합니다.
2. 원형 이미지에 `shape-outside: circle(50%)` 를 적용하고, 적용하지 않았을 때와 텍스트 배치를 비교하시기 바랍니다.
3. `float` 된 자식만 가진 부모에 배경색을 지정해 높이 붕괴를 재현한 뒤, 네 가지 해결 방법을 각각 적용하시기 바랍니다.
4. `float` 로 3열 그리드를 만들고, 각 열의 내용 길이를 다르게 했을 때 어떤 문제가 생기는지 확인하시기 바랍니다.
5. 위 4번과 같은 레이아웃을 Flexbox 로 다시 만들어 코드의 길이와 동작을 비교하시기 바랍니다.
6. `::first-letter` 와 `float` 로 첫 글자 강조를 구현하시기 바랍니다.

## 관련 페이지

- [16. display 와 요소의 흐름](16-CSS-Display-and-Flow)
- [17. position 과 쌓임 맥락](17-CSS-Position-and-Z-Index)
- [19. Flexbox](19-CSS-Flexbox)
