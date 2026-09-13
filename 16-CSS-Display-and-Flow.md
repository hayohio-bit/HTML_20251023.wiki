# 16. display 와 요소의 흐름

`display` 는 요소가 화면에서 어떤 방식으로 배치되는지를 정하는 속성입니다. 레이아웃의 출발점이 되는 개념이므로 정확히 이해해 두어야 합니다.

## 일반 흐름

CSS 는 별도의 배치 지시가 없으면 요소를 위에서 아래로, 그리고 왼쪽에서 오른쪽으로 차례대로 놓습니다. 이를 일반 흐름(normal flow)이라고 합니다.

이 흐름 안에서 요소는 크게 두 가지 성격을 가집니다. 한 줄 전체를 차지하는 블록(block) 성격과, 내용만큼만 차지하고 옆으로 이어지는 인라인(inline) 성격입니다.

## 블록 요소

```css
display: block;
```

특징은 다음과 같습니다.

- 부모의 가로 폭 전체를 차지합니다.
- 앞뒤로 줄이 바뀌므로 위아래로 쌓입니다.
- `width`, `height` 를 지정할 수 있습니다.
- 네 방향의 `margin` 과 `padding` 이 모두 적용됩니다.

기본이 블록인 태그는 다음과 같습니다.

`div`, `p`, `h1`~`h6`, `ul`, `ol`, `li`, `dl`, `dt`, `dd`, `table`, `form`, `fieldset`, `hr`, `pre`, `blockquote`, `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `figcaption`, `address`

## 인라인 요소

```css
display: inline;
```

특징은 다음과 같습니다.

- 내용의 크기만큼만 차지합니다.
- 줄이 바뀌지 않고 옆으로 이어집니다.
- **`width` 와 `height` 를 지정할 수 없습니다.**
- **상하 `margin` 이 적용되지 않습니다.** 좌우 `margin` 은 적용됩니다.
- `padding` 은 네 방향 모두 지정할 수 있지만, **상하 `padding` 은 주변 요소를 밀어내지 않습니다.** 배경은 늘어나지만 다른 줄과 겹칩니다.

기본이 인라인인 태그는 다음과 같습니다.

`span`, `a`, `strong`, `b`, `em`, `i`, `small`, `mark`, `del`, `ins`, `sub`, `sup`, `code`, `kbd`, `abbr`, `cite`, `q`, `label`, `br`

인라인 요소에 크기를 지정해야 한다면 `display: inline-block` 이나 `display: block` 으로 바꾸어야 합니다.

```css
/* 링크를 버튼처럼 만들려면 성격을 바꿔야 합니다 */
a.btn {
  display: inline-block;
  width: 120px;
  padding: 10px 0;
  text-align: center;
}
```

## 인라인 블록

```css
display: inline-block;
```

두 성격을 합친 값입니다.

- 옆으로 이어집니다(인라인의 성격).
- `width`, `height`, 네 방향의 `margin` 과 `padding` 이 모두 적용됩니다(블록의 성격).

버튼, 태그 배지, 가로 메뉴 항목처럼 나란히 놓으면서 크기를 지정해야 하는 요소에 적합합니다.

### 인라인 블록의 공백 문제

인라인 성격을 가지므로 HTML 소스의 줄바꿈과 공백이 글자 사이 공백처럼 렌더링됩니다.

```html
<div class="menu">
  <a href="#">홈</a>
  <a href="#">소개</a>
  <a href="#">문의</a>
</div>
```

각 링크 사이에 약 4px 의 빈 공간이 생깁니다. 해결 방법은 여러 가지가 있습니다.

```html
<!-- 방법 1: 태그를 붙여 씁니다. 가독성이 떨어집니다 -->
<div class="menu"><a href="#">홈</a><a href="#">소개</a></div>

<!-- 방법 2: 주석으로 공백을 없앱니다 -->
<div class="menu">
  <a href="#">홈</a><!--
  --><a href="#">소개</a>
</div>
```

```css
/* 방법 3: 부모의 font-size 를 0 으로 만들고 자식에서 되돌립니다 */
.menu { font-size: 0; }
.menu a { font-size: 16px; }

/* 방법 4: Flexbox 를 사용합니다. 현재 가장 권장되는 방법입니다 */
.menu { display: flex; gap: 16px; }
```

Flexbox 는 이 문제 자체가 발생하지 않고 `gap` 으로 간격을 명확하게 지정할 수 있으므로, 새로 작성하는 코드에서는 Flexbox 를 쓰는 편이 낫습니다.

## `display: none`

요소를 화면에서 완전히 제거합니다. 공간도 차지하지 않고 보조 기술도 읽지 않습니다.

```css
display: none;
```

`visibility: hidden` 및 `opacity: 0` 과의 차이는 [15. 배경, 테두리, 그림자](15-CSS-Backgrounds-and-Borders) 에서 정리했습니다. 요약하면 다음과 같습니다.

| 속성 | 화면 표시 | 공간 차지 | 전환 효과 | 보조 기술 |
| --- | --- | --- | --- | --- |
| `display: none` | 안 보임 | 안 함 | 불가능 | 읽지 않음 |
| `visibility: hidden` | 안 보임 | 함 | 가능 | 읽지 않음 |
| `opacity: 0` | 안 보임 | 함 | 가능 | 읽음 |

`display` 는 중간값이 없으므로 `transition` 으로 부드럽게 전환할 수 없습니다. 부드럽게 나타나게 하려면 `opacity` 와 `visibility` 를 조합하거나, `@starting-style` 같은 최신 기능을 사용해야 합니다.

## 표 관련 display 값

```css
display: table;         /* table 요소처럼 동작 */
display: table-row;     /* tr 처럼 동작 */
display: table-cell;    /* td 처럼 동작 */
display: table-header-group;
display: table-row-group;
```

`table-cell` 은 세로 가운데 정렬을 구현할 때 쓰였습니다. Flexbox 가 보급되기 전의 방법이며 현재는 잘 쓰지 않습니다.

```css
/* 예전 방식 */
.parent { display: table; width: 100%; height: 200px; }
.child  { display: table-cell; vertical-align: middle; text-align: center; }

/* 현재 방식 */
.parent { display: flex; align-items: center; justify-content: center; height: 200px; }
```

## 목록 항목

```css
display: list-item;
```

`li` 의 기본값입니다. 블록처럼 동작하면서 앞에 기호나 번호를 표시합니다.

```css
/* 일반 div 에 목록 기호를 붙일 수 있습니다 */
.custom-list-item {
  display: list-item;
  list-style-type: disc;
  margin-left: 20px;
}
```

## `display: flow-root`

블록 서식 문맥(Block Formatting Context)을 새로 만듭니다. 이름 그대로 흐름의 뿌리를 만드는 값입니다.

두 가지 문제를 해결합니다. 자식의 `margin` 이 부모를 밀어내는 마진 상쇄를 막고, 내부의 `float` 된 요소를 부모가 감싸게 만듭니다.

```css
.parent { display: flow-root; }
```

과거에는 같은 효과를 얻으려고 `overflow: hidden` 을 쓰거나 clearfix 기법을 사용했습니다. `flow-root` 는 내용이 잘리는 부작용 없이 같은 결과를 냅니다.

## `display` 의 두 값 표기

CSS Display Level 3 부터 `display` 는 바깥쪽 표시 유형과 안쪽 표시 유형을 각각 지정할 수 있습니다.

```css
display: block flow;         /* 기존의 block */
display: inline flow;        /* 기존의 inline */
display: block flow-root;    /* 기존의 flow-root */
display: block flex;         /* 기존의 flex */
display: inline flex;        /* 기존의 inline-flex */
display: block grid;         /* 기존의 grid */
```

- **바깥쪽 유형**: 이 요소가 부모 안에서 어떻게 배치되는지 정합니다(`block` 또는 `inline`).
- **안쪽 유형**: 이 요소의 자식들이 어떻게 배치되는지 정합니다(`flow`, `flow-root`, `flex`, `grid`).

`display: flex` 는 "바깥쪽은 블록처럼 동작하고 안쪽 자식은 flex 방식으로 배치한다" 는 의미입니다. 이 구조를 이해하면 `inline-flex` 와 `flex` 의 차이가 자연스럽게 이해됩니다.

한 값 표기가 여전히 널리 쓰이므로 실무에서는 기존 표기를 쓰셔도 됩니다.

## 레이아웃용 display 값

| 값 | 설명 | 다루는 페이지 |
| --- | --- | --- |
| `flex` | 1차원 레이아웃 컨테이너 | [19. Flexbox](19-CSS-Flexbox) |
| `inline-flex` | 인라인으로 배치되는 flex 컨테이너 | [19. Flexbox](19-CSS-Flexbox) |
| `grid` | 2차원 레이아웃 컨테이너 | [20. Grid](20-CSS-Grid) |
| `inline-grid` | 인라인으로 배치되는 grid 컨테이너 | [20. Grid](20-CSS-Grid) |

## 대체 요소

`img`, `video`, `input`, `select`, `textarea`, `iframe`, `canvas` 는 대체 요소(replaced element)라고 부릅니다. 내용이 CSS 의 서식 모델 바깥에서 결정되는 요소입니다.

대체 요소는 기본 `display` 가 `inline` 이지만, 인라인 요소와 달리 `width` 와 `height` 를 지정할 수 있습니다.

### 이미지 아래의 빈 공간

`img` 는 인라인이므로 글자의 기준선(baseline)에 맞춰 배치됩니다. 기준선 아래에는 알파벳의 g, y 같은 글자가 내려가는 공간이 있으므로, 이미지 아래에 약 4px 의 빈 공간이 생깁니다.

```css
/* 해결 방법 1 */
img { display: block; }

/* 해결 방법 2 */
img { vertical-align: middle; }   /* 또는 bottom, top */
```

이미지를 감싼 상자에 원인 모를 여백이 생겼다면 이 현상일 가능성이 높습니다.

### `object-fit`

대체 요소의 내용이 지정된 크기에 어떻게 맞춰질지 정합니다. `background-size` 와 비슷한 개념이지만 실제 요소에 적용됩니다.

```css
.thumb {
  width: 200px;
  height: 200px;
  object-fit: cover;        /* 비율 유지, 채우고 잘라 냄 */
  object-position: center;  /* 잘라 낼 기준 위치 */
}
```

| 값 | 동작 |
| --- | --- |
| `fill` | 비율을 무시하고 늘려 채웁니다. 기본값입니다 |
| `contain` | 비율을 유지하며 전체가 보이게 맞춥니다 |
| `cover` | 비율을 유지하며 가득 채우고 넘치는 부분을 잘라 냅니다 |
| `none` | 원본 크기를 유지합니다 |
| `scale-down` | `none` 과 `contain` 가운데 작은 쪽을 적용합니다 |

목록의 썸네일 크기를 통일할 때 필수적으로 쓰이는 속성입니다. `object-fit` 없이 `width` 와 `height` 를 함께 지정하면 이미지가 찌그러집니다.

## 요소의 성격을 바꾸는 실전 예시

```css
/* 링크를 버튼처럼 */
.btn {
  display: inline-block;
  padding: 12px 24px;
  background: #1a4f8a;
  color: #fff;
  border-radius: 6px;
  text-decoration: none;
}

/* 목록을 가로 메뉴로 */
.menu {
  display: flex;
  gap: 20px;
  list-style: none;
  padding: 0;
  margin: 0;
}

/* 링크 영역을 넓혀 클릭하기 쉽게 */
.menu a {
  display: block;
  padding: 12px 8px;
}

/* span 을 배지로 */
.badge {
  display: inline-block;
  min-width: 20px;
  padding: 2px 8px;
  background: #ef4444;
  color: #fff;
  border-radius: 10px;
  font-size: 12px;
  text-align: center;
}

/* 모바일에서만 숨기기 */
@media (max-width: 768px) {
  .desktop-only { display: none; }
}
```

`.menu a { display: block; }` 처럼 링크를 블록으로 바꾸는 방법은 실무에서 자주 쓰입니다. 인라인 상태에서는 글자 부분만 클릭할 수 있지만, 블록으로 바꾸면 `padding` 을 포함한 영역 전체가 클릭 대상이 되어 사용하기 편해집니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>display 실습</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: "Noto Sans KR", sans-serif; line-height: 1.7; padding: 24px; }
    .container { max-width: 760px; margin-inline: auto; }
    h2 { margin-top: 40px; }
    .demo { border: 1px dashed #cbd5e1; padding: 12px; margin-top: 8px; }

    /* 인라인 요소에는 크기가 적용되지 않습니다 */
    .inline-test {
      display: inline;
      width: 200px;      /* 무시됩니다 */
      height: 100px;     /* 무시됩니다 */
      margin: 40px 0;    /* 상하는 무시됩니다 */
      padding: 20px 10px;
      background: #fde68a;
    }

    /* inline-block 은 모두 적용됩니다 */
    .inline-block-test {
      display: inline-block;
      width: 160px;
      height: 60px;
      margin: 10px;
      padding: 8px;
      background: #bfdbfe;
    }

    /* inline-block 사이의 공백 */
    .gap-demo a {
      display: inline-block;
      padding: 8px 16px;
      background: #e0e7ff;
      text-decoration: none;
      color: #1e3a8a;
    }

    /* Flexbox 로 공백 문제를 해결합니다 */
    .flex-menu {
      display: flex;
      gap: 8px;
      list-style: none;
      padding: 0;
      margin: 0;
    }
    .flex-menu a {
      display: block;
      padding: 8px 16px;
      background: #dcfce7;
      text-decoration: none;
      color: #14532d;
    }

    /* 이미지 아래 빈 공간 */
    .img-wrap { background: #fecaca; display: inline-block; }
    .img-wrap img { width: 120px; }
    .img-fixed img { display: block; }

    /* object-fit */
    .thumbs { display: flex; gap: 12px; }
    .thumbs img {
      width: 120px; height: 120px;
      border-radius: 8px;
    }
    .fit-fill    { object-fit: fill; }
    .fit-cover   { object-fit: cover; }
    .fit-contain { object-fit: contain; background: #f1f5f9; }

    /* flow-root */
    .collapse { background: #fef3c7; }
    .collapse p { margin-top: 32px; background: #fff; }
    .flow-root { background: #d1fae5; display: flow-root; }
    .flow-root p { margin-top: 32px; background: #fff; }
  </style>
</head>
<body>
  <div class="container">
    <h1>display 실습</h1>

    <h2>inline 요소의 한계</h2>
    <div class="demo">
      앞 글자 <span class="inline-test">width 와 height 가 무시됩니다</span> 뒤 글자
    </div>

    <h2>inline-block</h2>
    <div class="demo">
      <span class="inline-block-test">크기가 적용됩니다</span>
      <span class="inline-block-test">두 번째 상자</span>
    </div>

    <h2>inline-block 사이의 공백</h2>
    <div class="demo gap-demo">
      <a href="#">홈</a>
      <a href="#">소개</a>
      <a href="#">문의</a>
    </div>

    <h2>Flexbox 로 해결</h2>
    <ul class="flex-menu demo">
      <li><a href="#">홈</a></li>
      <li><a href="#">소개</a></li>
      <li><a href="#">문의</a></li>
    </ul>

    <h2>이미지 아래 빈 공간</h2>
    <div class="demo">
      <span class="img-wrap"><img src="https://picsum.photos/120/80" alt=""></span>
      <span class="img-wrap img-fixed"><img src="https://picsum.photos/120/80" alt=""></span>
      <p>왼쪽 상자에는 이미지 아래에 붉은 여백이 보이고, 오른쪽은 보이지 않습니다.</p>
    </div>

    <h2>object-fit</h2>
    <div class="demo thumbs">
      <img class="fit-fill"    src="https://picsum.photos/300/200" alt="fill">
      <img class="fit-cover"   src="https://picsum.photos/300/200" alt="cover">
      <img class="fit-contain" src="https://picsum.photos/300/200" alt="contain">
    </div>

    <h2>flow-root 로 마진 상쇄 막기</h2>
    <div class="collapse"><p>노란 배경이 함께 밀려납니다.</p></div>
    <div class="flow-root"><p>초록 배경 안쪽에 여백이 생깁니다.</p></div>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **인라인 요소에 `width` 와 `height` 를 지정하고 적용되지 않는다고 생각합니다.** `display` 를 `inline-block` 이나 `block` 으로 바꿔야 합니다.
2. **인라인 요소에 상하 `margin` 을 지정합니다.** 적용되지 않습니다.
3. **`inline-block` 사이의 공백을 CSS 문제로 오해합니다.** HTML 소스의 줄바꿈이 원인입니다.
4. **이미지 아래의 빈 공간을 `margin` 으로 없애려 합니다.** `display: block` 이나 `vertical-align` 으로 해결해야 합니다.
5. **`width` 와 `height` 를 함께 지정한 이미지에 `object-fit` 을 넣지 않습니다.** 비율이 무시되어 찌그러집니다.
6. **`display: none` 에 `transition` 을 적용하려 합니다.** 중간값이 없어 동작하지 않습니다.
7. **`p` 안에 `div` 를 넣습니다.** 인라인 요소만 담을 수 있는 위치에 블록 요소를 넣으면 브라우저가 구조를 임의로 보정합니다.
8. **메뉴의 링크를 인라인 상태로 두고 `padding` 만 키웁니다.** 클릭 영역이 예상과 다르게 동작합니다. `display: block` 을 지정하시기 바랍니다.

## 연습 과제

1. `span` 에 `width`, `height`, 상하 `margin` 을 지정하고 무엇이 적용되지 않는지 확인한 뒤, `display: inline-block` 으로 바꿔 다시 확인하시기 바랍니다.
2. `inline-block` 으로 만든 메뉴에서 항목 사이의 공백을 측정하고, 네 가지 해결 방법을 각각 적용해 보시기 바랍니다.
3. 이미지를 감싼 상자에 배경색을 넣어 아래쪽 여백을 눈으로 확인한 뒤 제거하시기 바랍니다.
4. 가로세로 비율이 다른 이미지 세 장에 같은 `width` 와 `height` 를 지정하고, `object-fit` 의 다섯 가지 값을 각각 적용해 비교하시기 바랍니다.
5. 링크 메뉴에서 `display: block` 을 켜고 끄면서 클릭 가능한 영역이 어떻게 달라지는지 확인하시기 바랍니다.
6. 부모에 `display: flow-root` 를 켜고 끄면서 자식의 마진이 어떻게 처리되는지 확인하시기 바랍니다.

## 관련 페이지

- [13. 박스 모델](13-CSS-Box-Model)
- [17. position 과 쌓임 맥락](17-CSS-Position-and-Z-Index)
- [19. Flexbox](19-CSS-Flexbox)
