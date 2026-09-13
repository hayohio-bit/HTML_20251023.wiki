# 13. 박스 모델

CSS 에서 모든 요소는 사각형 상자로 계산됩니다. 이 상자의 구조와 크기 계산 방식을 박스 모델(box model)이라고 합니다. 레이아웃 문제의 상당수가 박스 모델을 정확히 이해하지 못해서 발생하므로, 이 페이지의 내용은 반드시 익혀 두어야 합니다.

## 박스의 네 영역

안쪽부터 바깥쪽 순서로 네 개의 영역이 있습니다.

```
┌─────────────────────────────────────┐
│            margin (바깥 여백)         │
│  ┌───────────────────────────────┐  │
│  │        border (테두리)          │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │    padding (안쪽 여백)    │  │  │
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │  content (내용)    │  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

| 영역 | 설명 |
| --- | --- |
| content | 글자와 이미지 같은 실제 내용이 들어가는 영역입니다. `width` 와 `height` 로 크기를 지정합니다 |
| padding | 내용과 테두리 사이의 여백입니다. 배경색이 여기까지 칠해집니다 |
| border | 테두리 선입니다 |
| margin | 테두리 바깥의 여백입니다. 항상 투명하며 배경색이 칠해지지 않습니다 |

개발자 도구에서 요소를 선택하면 Layout 또는 Computed 탭에 이 네 영역이 색으로 구분된 그림으로 표시됩니다. 각 영역의 실제 값을 확인할 수 있으므로 자주 활용하시기 바랍니다.

## `width` 와 `height`

기본 상태에서 `width` 와 `height` 는 **content 영역만**의 크기를 지정합니다.

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
}
```

이 상자가 화면에서 차지하는 실제 가로 폭은 200px 이 아닙니다.

```
200(content) + 20(왼쪽 padding) + 20(오른쪽 padding) + 5(왼쪽 border) + 5(오른쪽 border) = 250px
```

여기에 `margin` 이 더해지면 차지하는 공간은 더 넓어집니다.

### 관련 속성

| 속성 | 설명 |
| --- | --- |
| `width` / `height` | 기본 크기 |
| `min-width` / `min-height` | 최소 크기입니다. 이보다 작아지지 않습니다 |
| `max-width` / `max-height` | 최대 크기입니다. 이보다 커지지 않습니다 |

`min-width` 와 `max-width` 가 `width` 보다 우선합니다.

```css
.container {
  width: 100%;
  max-width: 1200px;   /* 넓은 화면에서도 1200px 을 넘지 않습니다 */
  margin: 0 auto;      /* 가운데 정렬 */
}

img {
  max-width: 100%;     /* 부모보다 커지지 않습니다 */
  height: auto;        /* 비율을 유지합니다 */
}
```

`max-width: 100%` 와 `height: auto` 조합은 이미지를 반응형으로 만드는 표준 방법입니다.

## `box-sizing`

크기 계산 방식을 바꾸는 속성입니다.

| 값 | `width` 가 포함하는 범위 |
| --- | --- |
| `content-box` | content 만 포함합니다. 기본값입니다 |
| `border-box` | content + padding + border 를 포함합니다 |

```css
.a {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
}
/* 실제 차지하는 폭: 250px */

.b {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 5px solid #333;
}
/* 실제 차지하는 폭: 200px, content 는 150px */
```

`border-box` 를 쓰면 지정한 `width` 가 곧 화면에서 차지하는 크기가 되므로 계산이 단순해집니다. 특히 `width: 50%` 인 상자에 `padding` 을 넣어도 두 개를 나란히 배치할 수 있습니다. `content-box` 에서는 합계가 100% 를 넘어 줄이 바뀝니다.

실무에서는 문서 전체에 `border-box` 를 적용하는 방식이 사실상 표준이 되었습니다.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

## `padding`

내용과 테두리 사이의 여백입니다. 음수 값을 지정할 수 없습니다.

```css
/* 개별 지정 */
padding-top: 10px;
padding-right: 20px;
padding-bottom: 10px;
padding-left: 20px;

/* 단축 표기 */
padding: 10px;                 /* 네 방향 모두 10px */
padding: 10px 20px;            /* 상하 10px, 좌우 20px */
padding: 10px 20px 30px;       /* 위 10px, 좌우 20px, 아래 30px */
padding: 10px 20px 30px 40px;  /* 위, 오른쪽, 아래, 왼쪽 (시계 방향) */
```

값이 네 개일 때의 순서는 위에서 시작해 시계 방향입니다. 위, 오른쪽, 아래, 왼쪽 순서를 외워 두시기 바랍니다. `margin`, `border-width` 도 같은 순서를 따릅니다.

`padding` 의 `%` 값은 세로 방향이라도 **부모의 너비**를 기준으로 계산됩니다.

`padding` 영역에는 배경색과 배경 이미지가 표시됩니다.

## `border`

### 기본 사용

```css
/* 단축 표기: 두께, 스타일, 색상 */
border: 1px solid #ccc;

/* 개별 속성 */
border-width: 2px;
border-style: dashed;
border-color: #06c;

/* 방향별 지정 */
border-top: 3px solid #333;
border-bottom: 1px dotted #999;
border-left: 4px solid #06c;
```

`border-style` 을 지정하지 않으면 기본값이 `none` 이므로 테두리가 보이지 않습니다. 두께와 색만 지정하고 스타일을 빠뜨리는 실수가 흔합니다.

### `border-style` 값

| 값 | 모양 |
| --- | --- |
| `none` | 없음(기본값) |
| `solid` | 실선 |
| `dashed` | 파선 |
| `dotted` | 점선 |
| `double` | 이중선 |
| `groove`, `ridge`, `inset`, `outset` | 입체 효과 |
| `hidden` | 없음. 표에서 테두리 충돌을 해결할 때 사용합니다 |

### `border-radius`

모서리를 둥글게 만듭니다.

```css
border-radius: 8px;                    /* 네 모서리 모두 */
border-radius: 8px 0;                  /* 왼쪽위·오른쪽아래 8px, 나머지 0 */
border-radius: 10px 20px 30px 40px;    /* 왼쪽위부터 시계 방향 */
border-radius: 50%;                    /* 정사각형이면 원이 됩니다 */

/* 가로 반지름과 세로 반지름을 다르게 지정합니다 */
border-radius: 50% / 20%;
```

원을 만들 때는 너비와 높이가 같아야 합니다.

```css
.avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  object-fit: cover;   /* 이미지가 찌그러지지 않게 잘라 채웁니다 */
}
```

### `outline`

`border` 와 비슷하지만 **박스 크기에 영향을 주지 않습니다.** 요소 바깥에 그려지므로 레이아웃이 밀리지 않습니다.

```css
:focus-visible {
  outline: 3px solid #06c;
  outline-offset: 2px;   /* 요소와 외곽선 사이의 간격 */
}
```

`outline-offset` 에는 음수도 지정할 수 있어 안쪽에 그릴 수 있습니다. 포커스 표시에는 `border` 대신 `outline` 을 쓰는 편이 적절합니다. `border` 를 쓰면 포커스를 받는 순간 요소 크기가 커져 주변 배치가 흔들립니다.

## `margin`

테두리 바깥의 여백입니다. `padding` 과 달리 **음수 값을 지정할 수 있습니다.**

```css
margin: 16px;
margin: 16px auto;             /* 상하 16px, 좌우 자동(가운데 정렬) */
margin: 0 0 24px;
margin-top: -10px;             /* 음수로 겹치게 만들 수 있습니다 */
```

### 가운데 정렬

블록 요소를 가로 가운데에 놓으려면 너비를 지정하고 좌우 `margin` 을 `auto` 로 둡니다.

```css
.container {
  width: 1000px;
  margin: 0 auto;
}
```

너비가 없으면 블록 요소가 부모의 전체 폭을 차지하므로 `auto` 로 나눌 남은 공간이 없어 동작하지 않습니다.

`margin-inline: auto` 로도 같은 결과를 얻을 수 있습니다. 이 속성은 글의 진행 방향을 기준으로 좌우를 지정하므로 다국어 사이트에서 유리합니다.

### 음수 마진

```css
/* 부모의 padding 을 뚫고 나가 전체 폭을 차지하게 만듭니다 */
.full-bleed {
  margin-left: -20px;
  margin-right: -20px;
}

/* 카드 사이 간격을 만들면서 마지막 열의 여백을 상쇄합니다 */
.row { margin-right: -16px; }
.card { margin-right: 16px; }
```

음수 마진은 유용하지만 요소가 겹치거나 넘칠 수 있어 예측이 어렵습니다. 현재는 Flexbox 의 `gap` 이나 Grid 로 해결할 수 있는 경우가 많으므로, 새로 작성하는 코드에서는 그쪽을 우선 고려하시기 바랍니다.

## 마진 상쇄

마진 상쇄(margin collapsing)는 초보자가 가장 자주 혼란을 겪는 현상입니다. **세로 방향의 인접한 margin 이 서로 합쳐져 큰 쪽 하나만 적용되는 동작**을 말합니다.

가로 방향에서는 발생하지 않습니다.

### 경우 1: 형제 요소 사이

```html
<p class="a">첫 번째</p>
<p class="b">두 번째</p>
```

```css
.a { margin-bottom: 30px; }
.b { margin-top: 20px; }
```

두 값이 더해져 50px 이 될 것 같지만 실제 간격은 **30px** 입니다. 큰 쪽만 적용됩니다.

### 경우 2: 부모와 첫째 자식 사이

```html
<div class="parent">
  <p class="child">내용</p>
</div>
```

```css
.parent { background: #eee; }
.child  { margin-top: 40px; }
```

자식의 위쪽 마진이 부모를 뚫고 나가 **부모 전체가 아래로 40px 밀려납니다.** 부모 안쪽에 여백이 생기는 것이 아닙니다.

이 현상을 막는 방법은 부모와 자식의 마진 사이에 무언가를 두는 것입니다.

```css
/* 방법 1: padding 을 넣습니다 */
.parent { padding-top: 1px; }

/* 방법 2: border 를 넣습니다 */
.parent { border-top: 1px solid transparent; }

/* 방법 3: overflow 값을 바꿔 새로운 블록 서식 문맥을 만듭니다 */
.parent { overflow: hidden; }

/* 방법 4: display 를 바꿉니다 */
.parent { display: flow-root; }   /* 부작용이 가장 적은 방법입니다 */

/* 방법 5: 부모를 flex 나 grid 컨테이너로 만듭니다 */
.parent { display: flex; flex-direction: column; }
```

`display: flow-root` 는 상쇄를 막는 목적으로 도입된 값입니다. `overflow: hidden` 처럼 내용이 잘리는 부작용이 없습니다.

### 경우 3: 빈 요소

내용, `padding`, `border` 가 모두 없는 요소는 자신의 위쪽 마진과 아래쪽 마진이 서로 상쇄됩니다.

### 상쇄가 일어나지 않는 경우

- Flexbox 나 Grid 의 아이템 사이
- `position: absolute` 또는 `fixed` 인 요소
- `float` 된 요소
- `overflow` 가 `visible` 이 아닌 요소의 내부와 외부 사이
- 인라인 블록 요소

Flexbox 와 Grid 에서는 마진 상쇄가 없고 `gap` 속성으로 간격을 지정할 수 있으므로, 현대적인 레이아웃에서는 이 문제를 마주칠 일이 줄어듭니다.

## `overflow`

내용이 상자보다 클 때의 처리 방식을 지정합니다.

| 값 | 동작 |
| --- | --- |
| `visible` | 넘친 내용이 그대로 보입니다. 기본값입니다 |
| `hidden` | 넘친 부분을 잘라 냅니다 |
| `scroll` | 항상 스크롤바를 표시합니다 |
| `auto` | 필요할 때만 스크롤바를 표시합니다 |
| `clip` | `hidden` 과 비슷하지만 스크롤 자체가 불가능합니다 |

```css
.scroll-area {
  height: 300px;
  overflow-y: auto;    /* 세로만 스크롤 */
  overflow-x: hidden;  /* 가로는 잘라 냄 */
}
```

`overflow-x` 와 `overflow-y` 를 다르게 지정할 때 주의할 점이 있습니다. 한쪽을 `visible` 로 두고 다른 쪽을 `hidden` 이나 `auto` 로 지정하면, `visible` 쪽이 자동으로 `auto` 로 바뀝니다.

### 텍스트 말줄임

한 줄로 자르고 말줄임표를 표시하려면 세 속성을 함께 지정해야 합니다.

```css
.ellipsis {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

여러 줄에서 자르려면 다음 방식을 사용합니다.

```css
.clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

## 크기 관련 키워드

```css
/* 내용에 딱 맞는 크기 */
width: fit-content;

/* 내용을 최대한 줄인 크기. 줄바꿈이 가능한 곳에서 모두 바꿉니다 */
width: min-content;

/* 내용을 줄바꿈 없이 표시했을 때의 크기 */
width: max-content;

/* 부모의 사용 가능한 너비를 채웁니다 */
width: stretch;
```

`fit-content` 는 버튼이나 배지처럼 내용 길이에 맞춰 크기가 정해져야 하는 요소에 유용합니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>박스 모델 실습</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }

    body {
      font-family: sans-serif;
      line-height: 1.6;
      margin: 0;
      padding: 24px;
      background: #f7f7f7;
    }

    .container {
      width: 100%;
      max-width: 760px;
      margin-inline: auto;
    }

    h2 { margin-top: 40px; }

    /* box-sizing 비교 */
    .compare { display: flex; gap: 16px; align-items: flex-start; }

    .content-box, .border-box {
      width: 200px;
      padding: 20px;
      border: 5px solid #1a4f8a;
      background: #dbeafe;
    }
    .content-box { box-sizing: content-box; }   /* 실제 폭 250px */
    .border-box  { box-sizing: border-box; }    /* 실제 폭 200px */

    /* 마진 상쇄 실험 */
    .collapse-demo {
      background: #fde68a;
      /* display: flow-root; 를 켜면 자식의 마진이 안쪽으로 들어옵니다 */
    }
    .collapse-demo p { margin-top: 40px; background: #fff; }

    .no-collapse {
      background: #bbf7d0;
      display: flow-root;   /* 상쇄를 막습니다 */
    }
    .no-collapse p { margin-top: 40px; background: #fff; }

    /* 카드 */
    .card {
      background: #fff;
      border: 1px solid #e5e7eb;
      border-left: 4px solid #1a4f8a;
      border-radius: 8px;
      padding: 16px 20px;
      margin-bottom: 16px;
    }

    /* 원형 아바타 */
    .avatar {
      width: 72px;
      height: 72px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid #fff;
      outline: 2px solid #1a4f8a;
      outline-offset: 0;
    }

    /* 스크롤 영역 */
    .scroll-area {
      height: 120px;
      overflow-y: auto;
      border: 1px solid #ccc;
      padding: 12px;
      background: #fff;
    }

    /* 한 줄 말줄임 */
    .ellipsis {
      width: 240px;
      overflow: hidden;
      white-space: nowrap;
      text-overflow: ellipsis;
      border: 1px dashed #999;
      padding: 6px;
      background: #fff;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>박스 모델 실습</h1>

    <h2>box-sizing 비교</h2>
    <div class="compare">
      <div class="content-box">content-box<br>실제 폭 250px</div>
      <div class="border-box">border-box<br>실제 폭 200px</div>
    </div>

    <h2>마진 상쇄</h2>
    <div class="collapse-demo">
      <p>부모의 노란 배경이 위로 올라오지 못하고 함께 밀려납니다.</p>
    </div>

    <h2>flow-root 로 상쇄 막기</h2>
    <div class="no-collapse">
      <p>부모의 초록 배경 안쪽에 여백이 생깁니다.</p>
    </div>

    <h2>카드와 아바타</h2>
    <div class="card">
      <img class="avatar" src="https://via.placeholder.com/72" alt="">
      <p>border-radius: 50% 로 만든 원형 이미지입니다.</p>
    </div>

    <h2>overflow</h2>
    <div class="scroll-area">
      <p>내용이 상자보다 길면 스크롤바가 나타납니다.</p>
      <p>두 번째 문단입니다.</p>
      <p>세 번째 문단입니다.</p>
      <p>네 번째 문단입니다.</p>
    </div>

    <h2>말줄임</h2>
    <p class="ellipsis">이 문장은 상자보다 길어서 끝부분이 말줄임표로 표시됩니다.</p>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`box-sizing: border-box` 를 지정하지 않고 `width: 50%` 에 `padding` 을 넣습니다.** 합계가 100% 를 넘어 두 개가 나란히 배치되지 않습니다.
2. **마진 상쇄를 모르고 여백이 사라졌다고 생각합니다.** 두 값이 더해지지 않고 큰 쪽만 적용됩니다.
3. **자식의 `margin-top` 이 부모를 밀어냅니다.** 부모에 `padding` 이나 `display: flow-root` 를 지정하시기 바랍니다.
4. **`border-style` 없이 두께와 색만 지정합니다.** 테두리가 표시되지 않습니다.
5. **`margin: 0 auto` 를 썼는데 가운데 정렬되지 않습니다.** 너비를 지정해야 하고, 인라인 요소에는 동작하지 않습니다.
6. **포커스 표시에 `border` 를 사용합니다.** 요소 크기가 변해 레이아웃이 흔들립니다. `outline` 을 쓰시기 바랍니다.
7. **`text-overflow: ellipsis` 만 지정합니다.** `overflow: hidden` 과 `white-space: nowrap` 이 함께 있어야 동작합니다.
8. **`padding` 에 음수를 지정하려 합니다.** 허용되지 않습니다. 음수가 필요하면 `margin` 을 사용해야 합니다.

## 연습 과제

1. 같은 `width`, `padding`, `border` 를 가진 상자를 `content-box` 와 `border-box` 로 각각 만들고, 개발자 도구에서 실제 차지하는 폭을 측정해 비교하시기 바랍니다.
2. `margin-bottom: 30px` 인 문단과 `margin-top: 20px` 인 문단을 이어 놓고 실제 간격이 얼마인지 측정하시기 바랍니다.
3. 부모 안에 `margin-top: 50px` 인 자식을 넣고, `display: flow-root` 를 켜고 끄면서 배경의 위치가 어떻게 달라지는지 확인하시기 바랍니다.
4. `padding: 10px 20px 30px 40px` 을 적용한 상자를 만들고 개발자 도구에서 각 방향의 값이 맞는지 확인하시기 바랍니다.
5. 정사각형 이미지에 `border-radius: 50%` 를 적용해 원형 아바타를 만드시기 바랍니다.
6. 제목이 길어질 때 한 줄로 자르고 말줄임표가 표시되는 카드 목록을 만드시기 바랍니다.

## 관련 페이지

- [12. 단위와 색상](12-CSS-Units-and-Colors)
- [15. 배경, 테두리, 그림자](15-CSS-Backgrounds-and-Borders)
- [16. display 와 요소의 흐름](16-CSS-Display-and-Flow)
