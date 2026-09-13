# 22. transition, transform, animation

이 페이지에서는 요소를 변형시키는 `transform`, 상태 변화를 부드럽게 잇는 `transition`, 그리고 여러 단계의 움직임을 만드는 `animation` 을 다룹니다.

## transform

요소를 이동, 회전, 확대, 기울이는 속성입니다.

`transform` 의 중요한 특징은 **레이아웃에 영향을 주지 않는다**는 것입니다. `left` 나 `margin` 으로 요소를 옮기면 주변 요소가 함께 밀리고 브라우저가 배치를 다시 계산해야 하지만, `transform` 은 이미 그려진 결과물을 화면에서 변형할 뿐입니다. 따라서 성능이 훨씬 좋습니다.

### 2D 변형 함수

```css
/* 이동 */
transform: translateX(20px);
transform: translateY(-10px);
transform: translate(20px, -10px);
transform: translate(-50%, -50%);   /* % 는 자기 자신의 크기 기준입니다 */

/* 확대와 축소 */
transform: scale(1.2);        /* 가로세로 1.2배 */
transform: scale(1.5, 0.8);   /* 가로 1.5배, 세로 0.8배 */
transform: scaleX(2);
transform: scaleY(0.5);

/* 회전. 양수는 시계 방향입니다 */
transform: rotate(45deg);
transform: rotate(-0.25turn);   /* turn 은 한 바퀴 단위입니다 */

/* 기울이기 */
transform: skewX(15deg);
transform: skewY(10deg);
transform: skew(15deg, 10deg);

/* 여러 개를 함께 적용합니다 */
transform: translate(20px, 10px) rotate(15deg) scale(1.1);
```

`transform` 의 `%` 값은 부모가 아니라 **자기 자신의 크기**를 기준으로 합니다. `translate(-50%, -50%)` 로 가운데 정렬을 구현할 수 있는 이유가 여기에 있습니다.

### 함수의 순서

`transform` 에 여러 함수를 나열하면 **왼쪽부터 순서대로** 적용됩니다. 순서가 바뀌면 결과가 달라집니다.

```css
/* 오른쪽으로 100px 이동한 뒤, 그 자리에서 회전합니다 */
transform: translateX(100px) rotate(45deg);

/* 45도 회전한 뒤, 회전된 좌표계 기준으로 이동합니다. 대각선으로 움직입니다 */
transform: rotate(45deg) translateX(100px);
```

### `transform-origin`

변형의 기준점입니다. 기본값은 요소의 정가운데(`50% 50%`)입니다.

```css
transform-origin: center;        /* 기본값 */
transform-origin: top left;
transform-origin: 0 0;
transform-origin: 100% 50%;
transform-origin: 20px 30px;
```

회전과 확대의 결과가 예상과 다르다면 기준점을 확인하시기 바랍니다. 문이 열리는 효과를 만들려면 기준점을 한쪽 끝에 두어야 합니다.

```css
.door { transform-origin: left center; transition: transform 0.4s; }
.door.open { transform: rotateY(-100deg); }
```

### 3D 변형

```css
transform: translateZ(50px);
transform: translate3d(10px, 20px, 30px);
transform: rotateX(45deg);    /* 가로축 기준 회전 */
transform: rotateY(45deg);    /* 세로축 기준 회전 */
transform: rotateZ(45deg);    /* rotate() 와 같습니다 */
transform: perspective(800px) rotateY(30deg);
```

3D 효과를 제대로 표현하려면 부모에 `perspective` 를 지정해야 합니다. 이 값은 보는 사람과 화면 사이의 거리이며, 작을수록 원근감이 강해집니다.

```css
.scene { perspective: 800px; }
.card  { transform-style: preserve-3d; }
.back  { backface-visibility: hidden; }   /* 뒷면을 숨깁니다 */
```

### 개별 변형 속성

`transform` 을 한 번에 지정하면 값을 하나만 바꾸고 싶어도 전체를 다시 써야 합니다. 최신 CSS 에서는 개별 속성으로 나누어 지정할 수 있습니다.

```css
.box {
  translate: 20px 10px;
  rotate: 45deg;
  scale: 1.2;
}

.box:hover {
  scale: 1.4;   /* 다른 값은 유지됩니다 */
}
```

개별 속성은 `translate`, `rotate`, `scale` 순으로 적용된 뒤 `transform` 속성이 마지막에 적용됩니다.

## transition

속성 값이 바뀔 때 그 변화를 시간에 걸쳐 부드럽게 잇습니다.

```css
.btn {
  background: #1a4f8a;
  transition: background 0.3s ease;
}

.btn:hover {
  background: #0d3766;
}
```

### 관련 속성

| 속성 | 설명 | 기본값 |
| --- | --- | --- |
| `transition-property` | 전환할 속성 이름 | `all` |
| `transition-duration` | 지속 시간 | `0s` |
| `transition-timing-function` | 속도 변화 곡선 | `ease` |
| `transition-delay` | 시작 전 대기 시간 | `0s` |

```css
transition-property: background-color, transform;
transition-duration: 0.3s, 0.5s;
transition-timing-function: ease-out;
transition-delay: 0s, 0.1s;

/* 단축 표기: property duration timing-function delay */
transition: background-color 0.3s ease-out 0s;

/* 여러 속성을 쉼표로 구분해 각각 지정합니다 */
transition: background-color 0.3s ease, transform 0.5s ease-out 0.1s;
```

`transition-duration` 의 기본값이 `0s` 이므로, 지속 시간을 지정하지 않으면 아무 효과도 나타나지 않습니다.

### `transition: all` 을 피해야 하는 이유

`all` 은 바뀌는 모든 속성에 전환을 적용합니다. 편리해 보이지만 다음 문제가 있습니다. 의도하지 않은 속성까지 전환되어 어색한 움직임이 생깁니다. 브라우저가 모든 속성의 변화를 감시해야 하므로 성능에 불리합니다. 페이지가 처음 그려질 때 예상치 못한 애니메이션이 나타나는 경우가 있습니다.

전환할 속성을 명시하시기 바랍니다.

```css
/* 권장하지 않는 방식 */
transition: all 0.3s;

/* 권장하는 방식 */
transition: transform 0.3s, box-shadow 0.3s;
```

### `transition-timing-function`

시간에 따른 속도 변화를 지정합니다.

| 값 | 동작 |
| --- | --- |
| `linear` | 처음부터 끝까지 일정한 속도 |
| `ease` | 느리게 시작해 빨라졌다가 느리게 끝납니다. 기본값 |
| `ease-in` | 느리게 시작해 점점 빨라집니다 |
| `ease-out` | 빠르게 시작해 점점 느려집니다 |
| `ease-in-out` | 느리게 시작하고 느리게 끝납니다 |
| `cubic-bezier(x1,y1,x2,y2)` | 곡선을 직접 정의합니다 |
| `steps(n)` | n 단계로 끊어서 움직입니다 |

화면에 나타나는 요소에는 `ease-out` 이, 사라지는 요소에는 `ease-in` 이 자연스럽다고 알려져 있습니다.

```css
/* 살짝 튀는 느낌 */
transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
```

Chrome 개발자 도구에서 `cubic-bezier` 값 옆의 아이콘을 누르면 곡선을 시각적으로 조절할 수 있습니다.

### 전환할 수 있는 속성

숫자로 표현되어 중간값을 계산할 수 있는 속성만 전환됩니다.

전환 가능한 속성은 `opacity`, `color`, `background-color`, `width`, `height`, `margin`, `padding`, `transform`, `box-shadow`, `border-radius`, `filter` 등입니다.

전환 불가능한 속성은 `display`, `position`, `font-family`, `background-image`(그라디언트 제외) 등입니다.

### `display: none` 을 부드럽게 전환하기

`display` 는 중간값이 없어 전환되지 않습니다. `opacity` 와 `visibility` 를 조합하는 방법이 널리 쓰입니다.

```css
.tooltip {
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s, visibility 0s 0.2s;
}

.trigger:hover .tooltip {
  opacity: 1;
  visibility: visible;
  transition: opacity 0.2s, visibility 0s 0s;
}
```

`visibility` 의 지연 시간을 조절하는 것이 핵심입니다. 나타날 때는 즉시 `visible` 로 바꾸고, 사라질 때는 `opacity` 전환이 끝난 뒤에 `hidden` 이 되게 합니다.

최신 브라우저에서는 `transition-behavior: allow-discrete` 와 `@starting-style` 로 더 간단하게 처리할 수 있습니다.

```css
.dialog {
  opacity: 0;
  display: none;
  transition: opacity 0.3s, display 0.3s allow-discrete;
}

.dialog.open {
  opacity: 1;
  display: block;
}

@starting-style {
  .dialog.open { opacity: 0; }
}
```

### 높이를 전환하기

`height: auto` 는 구체적인 값이 아니므로 전환되지 않습니다. 세 가지 대안이 있습니다.

```css
/* 방법 1: max-height 를 충분히 크게 잡습니다. 시간 계산이 부정확해집니다 */
.panel { max-height: 0; overflow: hidden; transition: max-height 0.3s; }
.panel.open { max-height: 500px; }

/* 방법 2: grid-template-rows 를 사용합니다 */
.panel-wrap { display: grid; grid-template-rows: 0fr; transition: grid-template-rows 0.3s; }
.panel-wrap.open { grid-template-rows: 1fr; }
.panel-wrap > div { overflow: hidden; }

/* 방법 3: 최신 브라우저에서 interpolate-size 를 사용합니다 */
:root { interpolate-size: allow-keywords; }
.panel { height: 0; overflow: hidden; transition: height 0.3s; }
.panel.open { height: auto; }
```

방법 2가 현재 가장 널리 쓰이는 방식입니다.

## animation

`transition` 은 두 상태 사이만 이을 수 있지만, `animation` 은 여러 단계를 정의하고 반복할 수 있습니다. 사용자의 동작 없이도 스스로 실행됩니다.

### `@keyframes`

애니메이션의 각 단계를 정의합니다.

```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 백분율로 여러 단계를 지정합니다 */
@keyframes bounce {
  0%   { transform: translateY(0); }
  25%  { transform: translateY(-24px); }
  50%  { transform: translateY(0); }
  75%  { transform: translateY(-12px); }
  100% { transform: translateY(0); }
}

/* 여러 시점에 같은 값을 지정할 수 있습니다 */
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%      { opacity: 0.4; }
}
```

`from` 은 `0%`, `to` 는 `100%` 와 같습니다.

### `animation` 속성

```css
.box {
  animation-name: fadeInUp;
  animation-duration: 0.6s;
  animation-timing-function: ease-out;
  animation-delay: 0.2s;
  animation-iteration-count: 1;
  animation-direction: normal;
  animation-fill-mode: both;
  animation-play-state: running;
}

/* 단축 표기 */
.box {
  animation: fadeInUp 0.6s ease-out 0.2s 1 normal both;
}

/* 자주 쓰이는 형태 */
.spinner { animation: spin 1s linear infinite; }
```

| 속성 | 값 | 설명 |
| --- | --- | --- |
| `animation-name` | 이름 | `@keyframes` 에서 정의한 이름 |
| `animation-duration` | 시간 | 한 번 실행되는 데 걸리는 시간 |
| `animation-timing-function` | 곡선 | `transition` 과 같은 값 |
| `animation-delay` | 시간 | 시작 전 대기 시간 |
| `animation-iteration-count` | 숫자, `infinite` | 반복 횟수 |
| `animation-direction` | `normal`, `reverse`, `alternate`, `alternate-reverse` | 진행 방향 |
| `animation-fill-mode` | `none`, `forwards`, `backwards`, `both` | 실행 전후의 상태 |
| `animation-play-state` | `running`, `paused` | 실행과 일시 정지 |

### `animation-fill-mode`

가장 헷갈리는 속성입니다. 애니메이션이 실행되지 않는 시간(시작 전, 종료 후)에 어떤 스타일을 적용할지 정합니다.

| 값 | 시작 전 | 종료 후 |
| --- | --- | --- |
| `none` | 원래 스타일 | 원래 스타일 |
| `forwards` | 원래 스타일 | 마지막 키프레임 상태 유지 |
| `backwards` | 첫 키프레임 상태 적용 | 원래 스타일 |
| `both` | 첫 키프레임 상태 적용 | 마지막 키프레임 상태 유지 |

기본값이 `none` 이므로, 애니메이션이 끝나면 요소가 원래 상태로 되돌아갑니다. 페이드 인 효과를 만들었는데 끝나자마자 다시 사라진다면 `animation-fill-mode: forwards` 를 지정하시기 바랍니다.

`animation-delay` 를 쓸 때는 `backwards` 나 `both` 가 필요합니다. 대기 시간 동안 요소가 원래 상태로 보이는 문제를 막습니다.

### `animation-direction`

```css
animation-direction: normal;              /* 0% → 100% */
animation-direction: reverse;             /* 100% → 0% */
animation-direction: alternate;           /* 0%→100%→0%→100% 반복 */
animation-direction: alternate-reverse;   /* 100%→0%→100% 반복 */
```

`alternate` 는 왕복 운동을 만들 때 유용합니다. 되돌아오는 키프레임을 따로 쓰지 않아도 됩니다.

## 성능

브라우저가 화면을 그리는 과정은 크게 세 단계입니다.

1. **레이아웃(layout)**: 각 요소의 위치와 크기를 계산합니다. 가장 비용이 큽니다.
2. **페인트(paint)**: 색과 이미지를 칠합니다.
3. **합성(composite)**: 그려진 층을 합쳐 화면에 표시합니다. 가장 저렴합니다.

`width`, `height`, `top`, `left`, `margin` 을 애니메이션하면 매 프레임마다 레이아웃부터 다시 계산해야 합니다. `background-color` 는 페인트부터 다시 합니다.

반면 **`transform` 과 `opacity` 는 합성 단계만 거칩니다.** GPU 가 처리할 수 있어 부드럽게 동작합니다.

```css
/* 권장하지 않는 방식: 매 프레임 레이아웃을 다시 계산합니다 */
.slide { transition: left 0.3s; }
.slide.open { left: 0; }

/* 권장하는 방식 */
.slide { transition: transform 0.3s; transform: translateX(-100%); }
.slide.open { transform: translateX(0); }
```

### `will-change`

애니메이션할 속성을 미리 알려 브라우저가 준비하게 합니다.

```css
.card { will-change: transform; }
```

남용하면 안 됩니다. 브라우저가 해당 요소를 위해 별도의 층을 만들어 메모리를 소비하기 때문입니다. 실제로 성능 문제를 확인한 뒤에만 사용하고, 애니메이션이 끝나면 제거하는 편이 좋습니다. 또한 `will-change` 는 새로운 쌓임 맥락을 만들므로 `z-index` 동작에 영향을 줍니다.

## 접근성

애니메이션은 전정기관 장애가 있는 사람에게 어지러움과 메스꺼움을 유발할 수 있습니다. 운영체제에서 동작 줄이기를 설정한 사용자를 존중해야 합니다.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

애니메이션을 완전히 없애기보다 크기를 줄이는 접근도 있습니다. 이동과 회전은 없애고 `opacity` 변화만 남기는 방식입니다.

깜박이는 애니메이션은 초당 3회를 넘지 않아야 합니다. 광과민성 발작을 유발할 수 있기 때문입니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>transition 과 animation</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: "Noto Sans KR", sans-serif; line-height: 1.7; padding: 24px; }
    .container { max-width: 800px; margin-inline: auto; }
    h2 { margin-top: 48px; }
    .row { display: flex; gap: 16px; flex-wrap: wrap; align-items: center; }

    /* 1. 버튼 hover 전환 */
    .btn {
      padding: 12px 24px;
      background: #1a4f8a;
      color: #fff;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-size: 1rem;
      transition: background-color 0.25s ease, transform 0.2s ease, box-shadow 0.25s ease;
    }
    .btn:hover {
      background: #0d3766;
      transform: translateY(-2px);
      box-shadow: 0 6px 16px rgb(26 79 138 / 30%);
    }
    .btn:active { transform: translateY(0); }

    /* 2. 카드 hover */
    .card {
      width: 220px;
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      padding: 20px;
      transition: transform 0.3s cubic-bezier(0.34, 1.3, 0.64, 1), box-shadow 0.3s;
    }
    .card:hover {
      transform: translateY(-6px) scale(1.02);
      box-shadow: 0 12px 28px rgb(0 0 0 / 12%);
    }

    /* 3. transform 함수 비교 */
    .shape {
      width: 80px; height: 80px;
      background: #60a5fa;
      display: grid;
      place-items: center;
      color: #fff;
      font-size: 12px;
      border-radius: 8px;
    }
    .t-rotate { transform: rotate(20deg); }
    .t-scale  { transform: scale(1.2); }
    .t-skew   { transform: skewX(-15deg); }
    .t-combo  { transform: translateX(10px) rotate(20deg) scale(0.9); }

    /* 4. transform-origin */
    .origin-demo { display: flex; gap: 40px; }
    .door {
      width: 90px; height: 110px;
      background: #f59e0b;
      transform-origin: left center;
      transition: transform 0.5s ease;
    }
    .origin-demo:hover .door { transform: perspective(600px) rotateY(-60deg); }

    /* 5. 로딩 스피너 */
    @keyframes spin {
      to { transform: rotate(360deg); }
    }
    .spinner {
      width: 40px; height: 40px;
      border: 4px solid #e5e7eb;
      border-top-color: #1a4f8a;
      border-radius: 50%;
      animation: spin 0.9s linear infinite;
    }

    /* 6. 순차적으로 나타나는 목록 */
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(16px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    .fade-list li {
      opacity: 0;
      animation: fadeInUp 0.5s ease-out both;
    }
    .fade-list li:nth-child(1) { animation-delay: 0.05s; }
    .fade-list li:nth-child(2) { animation-delay: 0.15s; }
    .fade-list li:nth-child(3) { animation-delay: 0.25s; }
    .fade-list li:nth-child(4) { animation-delay: 0.35s; }

    /* 7. 왕복 애니메이션 */
    @keyframes pulse {
      from { transform: scale(1);   opacity: 1; }
      to   { transform: scale(1.15); opacity: 0.6; }
    }
    .dot {
      width: 20px; height: 20px;
      border-radius: 50%;
      background: #ef4444;
      animation: pulse 0.8s ease-in-out infinite alternate;
    }

    /* 8. 툴팁: display 없이 부드럽게 */
    .tip-wrap { position: relative; display: inline-block; }
    .tip {
      position: absolute;
      bottom: calc(100% + 8px);
      left: 50%;
      transform: translateX(-50%) translateY(4px);
      background: #111827;
      color: #fff;
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 13px;
      white-space: nowrap;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.2s, transform 0.2s, visibility 0s 0.2s;
    }
    .tip-wrap:hover .tip {
      opacity: 1;
      visibility: visible;
      transform: translateX(-50%) translateY(0);
      transition: opacity 0.2s, transform 0.2s, visibility 0s 0s;
    }

    /* 9. 높이 전환: grid-template-rows */
    .accordion { border: 1px solid #e5e7eb; border-radius: 8px; overflow: hidden; }
    .accordion input { display: none; }
    .accordion label { display: block; padding: 14px 16px; background: #f8fafc; cursor: pointer; font-weight: 700; }
    .accordion .panel {
      display: grid;
      grid-template-rows: 0fr;
      transition: grid-template-rows 0.3s ease;
    }
    .accordion .panel > div { overflow: hidden; }
    .accordion .panel > div > p { margin: 0; padding: 16px; }
    .accordion input:checked ~ .panel { grid-template-rows: 1fr; }

    /* 10. 동작 줄이기 설정 존중 */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>transition 과 animation</h1>

    <h2>1. 버튼 전환</h2>
    <button class="btn">마우스를 올려 보세요</button>

    <h2>2. 카드 전환</h2>
    <div class="row">
      <div class="card"><h3>카드 A</h3><p>cubic-bezier 로 살짝 튀는 느낌을 주었습니다.</p></div>
      <div class="card"><h3>카드 B</h3><p>transform 과 box-shadow 만 전환합니다.</p></div>
    </div>

    <h2>3. transform 함수</h2>
    <div class="row">
      <div class="shape">기본</div>
      <div class="shape t-rotate">rotate</div>
      <div class="shape t-scale">scale</div>
      <div class="shape t-skew">skew</div>
      <div class="shape t-combo">combo</div>
    </div>

    <h2>4. transform-origin</h2>
    <div class="origin-demo">
      <div class="door"></div>
      <p>기준점을 왼쪽 끝에 두어 문이 열리는 효과를 만들었습니다. 마우스를 올려 보시기 바랍니다.</p>
    </div>

    <h2>5. 로딩 스피너</h2>
    <div class="spinner"></div>

    <h2>6. 순차적으로 나타나는 목록</h2>
    <ul class="fade-list">
      <li>첫 번째 항목</li>
      <li>두 번째 항목</li>
      <li>세 번째 항목</li>
      <li>네 번째 항목</li>
    </ul>

    <h2>7. 왕복 애니메이션</h2>
    <div class="dot"></div>

    <h2>8. 툴팁</h2>
    <span class="tip-wrap">
      <button class="btn">도움말</button>
      <span class="tip">display 대신 opacity 와 visibility 를 전환했습니다</span>
    </span>

    <h2>9. 아코디언</h2>
    <div class="accordion">
      <input type="checkbox" id="acc1">
      <label for="acc1">높이를 부드럽게 전환하려면</label>
      <div class="panel">
        <div>
          <p>height: auto 는 전환되지 않으므로 grid-template-rows 를 0fr 에서 1fr 로 전환합니다. 내용의 높이를 미리 알 필요가 없습니다.</p>
        </div>
      </div>
    </div>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`transition-duration` 을 지정하지 않습니다.** 기본값이 `0s` 이므로 아무 효과가 없습니다.
2. **`transition` 을 `:hover` 안에만 씁니다.** 마우스를 올릴 때는 부드럽지만 뗄 때는 즉시 돌아옵니다. 기본 상태에 지정해야 양방향 모두 적용됩니다.
3. **`transition: all` 을 씁니다.** 의도하지 않은 속성까지 전환되고 성능에도 불리합니다.
4. **`display: none` 을 전환하려 합니다.** 중간값이 없어 동작하지 않습니다.
5. **`height: auto` 를 전환하려 합니다.** `grid-template-rows` 나 `max-height` 를 사용하시기 바랍니다.
6. **`animation-fill-mode` 를 지정하지 않습니다.** 애니메이션이 끝나면 원래 상태로 되돌아갑니다.
7. **`left` 와 `top` 으로 애니메이션합니다.** 매 프레임 레이아웃을 다시 계산해 느려집니다. `transform` 을 쓰시기 바랍니다.
8. **`transform` 함수의 순서를 고려하지 않습니다.** 왼쪽부터 순서대로 적용되므로 결과가 달라집니다.
9. **`prefers-reduced-motion` 을 무시합니다.** 일부 사용자에게 신체적 불편을 줍니다.
10. **`will-change` 를 모든 요소에 지정합니다.** 메모리를 소비하고 쌓임 맥락을 만듭니다.

## 연습 과제

1. 버튼에 `transition` 을 기본 상태에 지정한 경우와 `:hover` 안에 지정한 경우를 비교하시기 바랍니다.
2. `transform: translateX(100px) rotate(45deg)` 와 `rotate(45deg) translateX(100px)` 의 결과를 나란히 놓고 확인하시기 바랍니다.
3. `transform-origin` 을 `center`, `top left`, `bottom right` 로 바꿔 가며 회전 결과를 비교하시기 바랍니다.
4. `@keyframes` 로 로딩 스피너를 만들고, `animation-timing-function` 을 `linear` 와 `ease` 로 각각 지정해 차이를 확인하시기 바랍니다.
5. `animation-delay` 를 `nth-child` 로 다르게 지정해 목록이 순차적으로 나타나게 만드시기 바랍니다. `animation-fill-mode` 를 지우면 어떻게 되는지도 확인합니다.
6. `left` 로 움직이는 애니메이션과 `transform: translateX` 로 움직이는 애니메이션을 만들고, 개발자 도구의 Performance 탭에서 프레임 처리 시간을 비교하시기 바랍니다.
7. `grid-template-rows: 0fr` 에서 `1fr` 로 전환하는 아코디언을 만드시기 바랍니다.
8. 운영체제에서 동작 줄이기를 켠 뒤 자신이 만든 애니메이션이 실제로 줄어드는지 확인하시기 바랍니다.

## 관련 페이지

- [15. 배경, 테두리, 그림자](15-CSS-Backgrounds-and-Borders)
- [17. position 과 쌓임 맥락](17-CSS-Position-and-Z-Index)
- [23. CSS 변수와 최신 기능](23-CSS-Variables-and-Modern-Features)
