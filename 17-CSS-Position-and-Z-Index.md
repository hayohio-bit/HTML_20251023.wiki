# 17. position 과 쌓임 맥락

`position` 은 요소를 일반 흐름에서 벗어나게 하거나 위치를 이동시키는 속성입니다. 고정 메뉴, 팝업, 배지, 툴팁을 만들 때 반드시 필요합니다.

## `position` 의 다섯 가지 값

| 값 | 일반 흐름 | 기준점 | 주요 용도 |
| --- | --- | --- | --- |
| `static` | 유지 | 없음 | 기본값 |
| `relative` | 유지 | 원래 자기 위치 | 살짝 이동, `absolute` 의 기준 만들기 |
| `absolute` | 벗어남 | 가장 가까운 위치 지정 조상 | 배지, 툴팁, 겹치는 요소 |
| `fixed` | 벗어남 | 뷰포트 | 고정 헤더, 화면 하단 버튼 |
| `sticky` | 유지 | 스크롤 조상 | 스크롤하다 붙는 헤더 |

위치를 지정하는 속성은 `top`, `right`, `bottom`, `left` 네 가지이며, `inset` 으로 한 번에 지정할 수도 있습니다.

```css
top: 20px; right: 0; bottom: 20px; left: 0;

/* 위와 같습니다 */
inset: 20px 0;

/* 네 방향 모두 0 */
inset: 0;
```

## `static`

기본값입니다. 일반 흐름에 따라 배치되며 `top`, `left` 같은 위치 속성이 **무시됩니다.** `z-index` 도 적용되지 않습니다.

```css
.box { position: static; top: 50px; }   /* top 은 아무 효과가 없습니다 */
```

## `relative`

일반 흐름에서 차지하는 공간은 그대로 유지한 채, 원래 있어야 할 위치를 기준으로 이동합니다.

```css
.box {
  position: relative;
  top: 10px;
  left: 20px;   /* 원래 위치에서 오른쪽으로 20px, 아래로 10px 이동합니다 */
}
```

중요한 점은 **원래 자리가 비워지지 않는다**는 것입니다. 주변 요소는 이 요소가 원래 위치에 있는 것처럼 배치되므로, 이동한 요소가 다른 요소와 겹칠 수 있습니다.

`relative` 의 가장 중요한 용도는 이동이 아니라 **`absolute` 자식의 기준점을 만드는 것**입니다.

```css
.card {
  position: relative;   /* 이동값을 주지 않아도 기준점 역할을 합니다 */
}
.card .badge {
  position: absolute;
  top: 8px;
  right: 8px;
}
```

## `absolute`

일반 흐름에서 완전히 벗어납니다. 원래 차지하던 공간이 사라지므로 뒤에 오는 요소가 그 자리를 채웁니다.

기준점은 **가장 가까운 위치 지정 조상**입니다. 위치 지정 조상이란 `position` 값이 `static` 이 아닌 조상 요소를 말합니다. 그런 조상이 하나도 없으면 문서의 최초 컨테이닝 블록, 즉 사실상 페이지 전체가 기준이 됩니다.

```html
<div class="outer">
  <div class="middle">
    <div class="target">기준점 찾기</div>
  </div>
</div>
```

```css
.outer  { position: relative; }   /* .target 의 기준이 됩니다 */
.middle { position: static; }     /* 기준이 되지 않습니다 */
.target { position: absolute; top: 0; left: 0; }
```

`.middle` 에 `position: relative` 를 추가하면 기준이 `.middle` 로 바뀝니다. 가장 가까운 조상이 우선합니다.

`absolute` 요소가 화면 엉뚱한 곳에 나타난다면, 대부분 부모에 `position: relative` 를 빠뜨린 경우입니다.

### 크기의 자동 결정

`absolute` 요소에 `width` 를 지정하지 않으면 내용 크기만큼만 차지합니다. 서로 마주 보는 두 방향을 동시에 지정하면 그만큼 늘어납니다.

```css
/* 내용 크기만큼 */
.a { position: absolute; top: 0; left: 0; }

/* 부모의 전체 너비를 차지합니다 */
.b { position: absolute; top: 0; left: 0; right: 0; }

/* 부모를 완전히 덮습니다 */
.c { position: absolute; inset: 0; }
```

### 가운데 정렬

```css
/* 방법 1: transform 사용. 요소 크기를 몰라도 됩니다 */
.center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

/* 방법 2: inset 과 margin auto. 크기를 알아야 합니다 */
.center2 {
  position: absolute;
  inset: 0;
  width: 200px;
  height: 100px;
  margin: auto;
}
```

방법 1이 널리 쓰입니다. `top: 50%` 는 요소의 왼쪽 위 모서리를 부모 높이의 절반 위치에 놓으므로, `translate(-50%, -50%)` 로 자기 크기의 절반만큼 되돌려야 정확히 가운데에 놓입니다.

## `fixed`

일반 흐름에서 벗어나며 **뷰포트**를 기준으로 배치됩니다. 스크롤해도 화면의 같은 위치에 머무릅니다.

```css
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  background: #fff;
  z-index: 100;
}

/* 고정 헤더에 내용이 가려지지 않게 여백을 줍니다 */
body { padding-top: 60px; }
```

고정 헤더를 만들 때는 그 높이만큼 본문에 여백을 주어야 합니다. `fixed` 요소는 흐름에서 벗어나 있어 다른 요소를 밀어내지 않기 때문입니다.

### `fixed` 가 뷰포트를 기준으로 하지 않는 경우

조상 요소에 `transform`, `filter`, `perspective`, `backdrop-filter`, `will-change`, `contain: paint` 가운데 하나라도 지정되어 있으면, 그 조상이 기준이 됩니다. 애니메이션을 적용한 컨테이너 안에서 `fixed` 가 예상대로 동작하지 않는다면 이 규칙을 확인하시기 바랍니다.

## `sticky`

일반 흐름을 유지하다가, 스크롤이 지정한 위치에 도달하면 그 자리에 고정됩니다. `relative` 와 `fixed` 를 합친 동작입니다.

```css
.section-title {
  position: sticky;
  top: 0;
  background: #fff;
  z-index: 10;
}
```

### `sticky` 가 동작하지 않는 흔한 원인

1. **`top`, `bottom`, `left`, `right` 가운데 하나도 지정하지 않았습니다.** 임계값이 없으면 고정될 기준이 없어 아무 일도 일어나지 않습니다.
2. **부모에 `overflow: hidden`, `auto`, `scroll` 이 지정되어 있습니다.** 이 경우 스크롤 컨테이너가 부모로 바뀌어 예상과 다르게 동작합니다.
3. **부모의 높이가 요소와 같습니다.** 부모 영역을 벗어날 수 없으므로 붙어 있을 구간이 없습니다.

`sticky` 요소는 **부모 요소의 범위 안에서만** 고정됩니다. 부모가 화면 밖으로 나가면 함께 사라집니다. 이 성질을 이용해 구역별 제목이 차례로 교체되는 효과를 만들 수 있습니다.

## `z-index` 와 쌓임 순서

요소가 겹칠 때 무엇이 위에 표시될지 정하는 속성입니다.

```css
.back  { position: absolute; z-index: 1; }
.front { position: absolute; z-index: 2; }   /* 위에 표시됩니다 */
```

### 기본 쌓임 순서

`z-index` 를 지정하지 않았을 때 브라우저는 다음 순서로 요소를 쌓습니다. 아래로 갈수록 위에 표시됩니다.

1. 쌓임 맥락을 만드는 요소의 배경과 테두리
2. `z-index` 가 음수인 요소
3. 일반 흐름의 블록 요소
4. `float` 된 요소
5. 일반 흐름의 인라인 요소
6. `z-index: 0` 이거나 `auto` 인 위치 지정 요소
7. `z-index` 가 양수인 요소

같은 층에서는 **HTML 에서 나중에 나온 요소가 위에** 표시됩니다.

### `z-index` 가 적용되지 않는 경우

`z-index` 는 `position` 값이 `static` 이 아닌 요소에만 적용됩니다. Flexbox 와 Grid 의 아이템은 예외적으로 `static` 상태에서도 `z-index` 가 적용됩니다.

```css
/* 동작하지 않습니다 */
.box { z-index: 10; }

/* 동작합니다 */
.box { position: relative; z-index: 10; }
```

## 쌓임 맥락

쌓임 맥락(stacking context)은 `z-index` 를 이해하는 데 가장 중요한 개념입니다.

쌓임 맥락이란 요소들이 서로 겹치는 순서를 계산하는 **독립된 그룹**입니다. 하나의 쌓임 맥락 안에 있는 요소들은 그 안에서만 순서를 겨루고, 바깥의 요소와는 그룹 단위로 비교됩니다.

### 왜 문제가 되는가

```html
<div class="parent-a">        <!-- z-index: 1 -->
  <div class="child">z-index: 9999</div>
</div>
<div class="parent-b">        <!-- z-index: 2 -->
  <div>일반 요소</div>
</div>
```

```css
.parent-a { position: relative; z-index: 1; }
.parent-b { position: relative; z-index: 2; }
.child    { position: absolute; z-index: 9999; }
```

`.child` 의 `z-index` 가 9999 인데도 `.parent-b` 아래에 표시됩니다. `.parent-a` 가 쌓임 맥락을 만들었기 때문에 `.child` 는 그 안에 갇히고, 바깥에서는 `.parent-a` 전체가 `z-index: 1` 인 하나의 덩어리로 취급되기 때문입니다.

**부모의 쌓임 맥락을 자식이 뚫고 나갈 수 없습니다.** `z-index` 값을 아무리 키워도 소용없습니다.

### 쌓임 맥락을 만드는 조건

다음 가운데 하나라도 해당하면 그 요소는 새로운 쌓임 맥락을 만듭니다.

- 문서의 루트 요소(`<html>`)
- `position` 이 `relative`, `absolute` 이면서 `z-index` 가 `auto` 가 아닌 요소
- `position` 이 `fixed` 또는 `sticky` 인 요소(`z-index` 와 무관)
- `opacity` 가 1 보다 작은 요소
- `transform`, `filter`, `backdrop-filter`, `perspective`, `clip-path`, `mask` 가 `none` 이 아닌 요소
- `isolation: isolate` 인 요소
- `will-change` 에 위 속성 가운데 하나가 지정된 요소
- `mix-blend-mode` 가 `normal` 이 아닌 요소
- Flexbox 나 Grid 의 자식 가운데 `z-index` 가 `auto` 가 아닌 요소
- `contain: layout`, `contain: paint` 인 요소

`opacity: 0.99` 하나만으로도 쌓임 맥락이 생긴다는 점에 주의하시기 바랍니다. 애니메이션이나 반투명 효과를 넣은 뒤 갑자기 `z-index` 가 동작하지 않게 되는 원인이 대부분 여기에 있습니다.

### 해결 방법

1. 문제가 되는 부모의 `z-index` 를 조정합니다.
2. 겹쳐야 하는 요소를 쌓임 맥락 바깥으로 옮깁니다. 모달이나 툴팁을 `<body>` 직계 자식으로 옮기는 방식이 널리 쓰이며, 이를 포털(portal) 패턴이라고 부릅니다.
3. 최신 브라우저에서는 `popover` 속성이나 `<dialog>` 의 `showModal()` 을 사용하면 최상위 레이어(top layer)에 표시되어 쌓임 맥락의 영향을 받지 않습니다.

### `isolation: isolate`

의도적으로 쌓임 맥락을 만드는 속성입니다. `z-index` 를 지정하지 않고도 그룹을 분리할 수 있습니다.

```css
.widget { isolation: isolate; }
```

### `z-index` 값 관리

`z-index: 99999` 같은 값을 남발하면 어떤 요소가 위에 와야 하는지 알 수 없게 됩니다. 프로젝트 전체에서 사용할 값을 미리 정해 두는 편이 좋습니다.

```css
:root {
  --z-base: 0;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-header: 300;
  --z-overlay: 400;
  --z-modal: 500;
  --z-toast: 600;
}

.modal { z-index: var(--z-modal); }
```

## 실전 예시

### 카드 위의 배지

```css
.card { position: relative; }
.card .badge {
  position: absolute;
  top: 8px;
  right: 8px;
  padding: 2px 8px;
  background: #ef4444;
  color: #fff;
  border-radius: 10px;
  font-size: 12px;
}
```

### 이미지 위의 설명 층

```css
.thumb { position: relative; overflow: hidden; }
.thumb img { display: block; width: 100%; }
.thumb .caption {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 12px;
  background: linear-gradient(transparent, rgb(0 0 0 / 70%));
  color: #fff;
}
```

### 화면 전체를 덮는 모달

```css
.overlay {
  position: fixed;
  inset: 0;
  background: rgb(0 0 0 / 50%);
  display: grid;
  place-items: center;
  z-index: 500;
}
.modal {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  max-width: 480px;
  width: calc(100% - 32px);
  max-height: 80vh;
  overflow-y: auto;
}
```

### 스크롤하면 붙는 표 머리글

```css
thead th {
  position: sticky;
  top: 0;
  background: #f3f4f6;
  z-index: 1;
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>position 실습</title>
  <style>
    :root {
      --z-sticky: 200;
      --z-header: 300;
      --z-overlay: 400;
    }
    * { box-sizing: border-box; }
    body {
      font-family: "Noto Sans KR", sans-serif;
      line-height: 1.7;
      margin: 0;
      padding-top: 56px;   /* 고정 헤더 높이만큼 */
    }

    /* fixed 헤더 */
    .site-header {
      position: fixed;
      top: 0; left: 0; right: 0;
      height: 56px;
      display: flex;
      align-items: center;
      padding: 0 20px;
      background: #1a4f8a;
      color: #fff;
      z-index: var(--z-header);
    }

    .container { max-width: 760px; margin-inline: auto; padding: 24px 20px 80px; }
    h2 { margin-top: 48px; }

    /* relative 로 이동 */
    .rel-demo { background: #e0e7ff; padding: 12px; }
    .rel-moved {
      position: relative;
      top: 12px;
      left: 24px;
      background: #fbbf24;
      padding: 8px;
    }

    /* absolute 배지 */
    .card {
      position: relative;
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 16px;
    }
    .badge {
      position: absolute;
      top: 10px;
      right: 10px;
      padding: 2px 10px;
      background: #ef4444;
      color: #fff;
      border-radius: 10px;
      font-size: 12px;
    }

    /* 이미지 위 설명 층 */
    .thumb {
      position: relative;
      overflow: hidden;
      border-radius: 12px;
      max-width: 400px;
    }
    .thumb img { display: block; width: 100%; }
    .thumb .caption {
      position: absolute;
      inset: auto 0 0 0;
      padding: 16px;
      background: linear-gradient(transparent, rgb(0 0 0 / 75%));
      color: #fff;
    }

    /* absolute 가운데 정렬 */
    .center-demo {
      position: relative;
      height: 160px;
      background: #f1f5f9;
      border-radius: 12px;
    }
    .center-demo .centered {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: #1a4f8a;
      color: #fff;
      padding: 10px 20px;
      border-radius: 8px;
    }

    /* sticky 제목 */
    .sticky-title {
      position: sticky;
      top: 56px;
      background: #fef3c7;
      padding: 8px 12px;
      border-radius: 6px;
      z-index: var(--z-sticky);
      margin: 0 0 12px;
    }
    .long-section { height: 400px; background: #fafafa; padding: 12px; }

    /* 쌓임 맥락 문제 재현 */
    .stack-a, .stack-b {
      position: relative;
      width: 200px;
      height: 90px;
      padding: 10px;
      color: #fff;
    }
    .stack-a { z-index: 1; background: #0ea5e9; }
    .stack-b { z-index: 2; background: #22c55e; margin-top: -50px; margin-left: 60px; }
    .stack-a .trapped {
      position: absolute;
      top: 40px; left: 40px;
      z-index: 9999;         /* 9999 여도 .stack-b 아래에 놓입니다 */
      background: #ef4444;
      padding: 6px 10px;
    }
  </style>
</head>
<body>
  <header class="site-header">고정 헤더 (position: fixed)</header>

  <div class="container">
    <h2>relative 로 이동</h2>
    <div class="rel-demo">
      일반 흐름의 글자입니다.
      <span class="rel-moved">relative 로 이동한 요소</span>
      원래 자리는 비워지지 않습니다.
    </div>

    <h2>absolute 배지</h2>
    <div class="card">
      <span class="badge">NEW</span>
      <h3>상품 이름</h3>
      <p>카드에 position: relative 를 지정해 배지의 기준점을 만들었습니다.</p>
    </div>

    <h2>이미지 위 설명 층</h2>
    <div class="thumb">
      <img src="https://picsum.photos/400/260" alt="예시 사진">
      <p class="caption">absolute 로 배치한 설명입니다.</p>
    </div>

    <h2>absolute 가운데 정렬</h2>
    <div class="center-demo">
      <div class="centered">translate(-50%, -50%)</div>
    </div>

    <h2>sticky 제목</h2>
    <h3 class="sticky-title">1장. 스크롤해 보시기 바랍니다</h3>
    <div class="long-section">이 영역을 스크롤하면 제목이 헤더 아래에 붙습니다.</div>

    <h2>쌓임 맥락의 함정</h2>
    <div class="stack-a">
      z-index: 1
      <div class="trapped">z-index: 9999</div>
    </div>
    <div class="stack-b">z-index: 2</div>
    <p style="margin-top:60px;">
      빨간 상자의 z-index 는 9999 이지만, 부모가 만든 쌓임 맥락 안에 갇혀
      초록 상자 아래에 표시됩니다.
    </p>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`absolute` 자식의 부모에 `position: relative` 를 빠뜨립니다.** 기준점이 페이지 전체가 되어 엉뚱한 위치에 표시됩니다.
2. **`z-index` 를 `position: static` 인 요소에 지정합니다.** 적용되지 않습니다.
3. **부모의 쌓임 맥락을 고려하지 않고 `z-index` 값만 키웁니다.** 값을 아무리 키워도 부모를 넘어설 수 없습니다.
4. **`opacity` 나 `transform` 이 쌓임 맥락을 만든다는 사실을 모릅니다.** 애니메이션을 추가한 뒤 `z-index` 가 깨지는 원인입니다.
5. **고정 헤더를 만들고 본문에 여백을 주지 않습니다.** 첫 부분이 헤더에 가려집니다.
6. **`sticky` 에 `top` 을 지정하지 않습니다.** 아무 일도 일어나지 않습니다.
7. **`sticky` 의 부모에 `overflow: hidden` 이 걸려 있습니다.** 동작하지 않는 흔한 원인입니다.
8. **`fixed` 요소의 조상에 `transform` 이 있습니다.** 뷰포트가 아니라 그 조상이 기준이 됩니다.
9. **`z-index: 99999` 를 남발합니다.** 값의 체계를 정해 두시기 바랍니다.

## 연습 과제

1. 카드 오른쪽 위에 배지를 붙이되, 부모의 `position: relative` 를 지우면 배지가 어디로 이동하는지 확인하시기 바랍니다.
2. `relative` 로 요소를 이동한 뒤, 원래 자리가 비워지는지 아니면 유지되는지 확인하시기 바랍니다. `absolute` 로 바꿔 차이를 비교합니다.
3. 고정 헤더를 만들고 본문 여백을 주지 않았을 때 어떤 문제가 생기는지 확인하시기 바랍니다.
4. 표의 `thead th` 에 `position: sticky; top: 0` 을 적용하고, 부모에 `overflow: hidden` 을 추가하면 어떻게 되는지 확인하시기 바랍니다.
5. 위 종합 예시의 쌓임 맥락 문제를 재현한 뒤, `.stack-a` 의 `z-index` 를 지워서 빨간 상자가 위로 올라오는지 확인하시기 바랍니다.
6. 부모에 `opacity: 0.99` 를 추가하면 자식의 `z-index` 가 어떻게 되는지 실험하시기 바랍니다.
7. `position: fixed` 로 화면 전체를 덮는 모달을 만들고, 안의 내용을 가운데에 배치하시기 바랍니다.

## 관련 페이지

- [16. display 와 요소의 흐름](16-CSS-Display-and-Flow)
- [18. float 와 clear](18-CSS-Float-and-Clear)
- [22. transition, transform, animation](22-CSS-Transition-Transform-Animation)
