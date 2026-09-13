# 15. 배경, 테두리, 그림자

이 페이지에서는 요소의 배경을 지정하는 속성, 그라디언트, 그림자, 그리고 투명도를 다룹니다.

## 배경색

```css
background-color: #f5f5f5;
background-color: rgb(0 102 204 / 50%);
background-color: transparent;   /* 기본값 */
```

배경색은 content 영역과 padding 영역, 그리고 border 아래까지 칠해집니다. margin 영역에는 칠해지지 않습니다.

`border` 가 점선이나 파선이면 그 틈으로 배경색이 비칩니다. 이 동작은 `background-clip` 으로 바꿀 수 있습니다.

```css
background-clip: border-box;    /* 테두리 바깥쪽까지. 기본값 */
background-clip: padding-box;   /* 테두리 안쪽까지 */
background-clip: content-box;   /* 내용 영역까지만 */
background-clip: text;          /* 글자 모양으로 잘라 냅니다 */
```

`background-clip: text` 는 그라디언트 글자를 만들 때 사용합니다.

```css
.gradient-text {
  background: linear-gradient(90deg, #06c, #0c6);
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
}
```

## 배경 이미지

### `background-image`

```css
background-image: url("img/pattern.png");
background-image: url("../img/hero.jpg");

/* 여러 장을 겹칠 수 있습니다. 먼저 쓴 것이 위에 옵니다 */
background-image: url("overlay.png"), url("photo.jpg");
```

### `background-repeat`

```css
background-repeat: repeat;      /* 가로세로 반복. 기본값 */
background-repeat: repeat-x;    /* 가로만 반복 */
background-repeat: repeat-y;    /* 세로만 반복 */
background-repeat: no-repeat;   /* 반복하지 않음 */
background-repeat: space;       /* 잘리지 않게 간격을 두고 반복 */
background-repeat: round;       /* 잘리지 않게 크기를 조정해 반복 */
```

### `background-position`

이미지의 위치를 지정합니다.

```css
background-position: center;
background-position: top right;
background-position: 50% 50%;
background-position: 20px 40px;      /* 왼쪽에서 20px, 위에서 40px */
background-position: right 20px bottom 10px;   /* 오른쪽에서 20px, 아래에서 10px */
```

값이 두 개일 때 첫 번째가 가로, 두 번째가 세로입니다. 하나만 쓰면 두 번째는 `center` 로 처리됩니다.

### `background-size`

```css
background-size: auto;        /* 원본 크기. 기본값 */
background-size: 200px 100px; /* 너비, 높이 */
background-size: 100% auto;
background-size: cover;       /* 영역을 가득 채웁니다. 일부가 잘릴 수 있습니다 */
background-size: contain;     /* 이미지 전체가 보이게 맞춥니다. 빈 공간이 생길 수 있습니다 */
```

`cover` 와 `contain` 의 차이는 자주 쓰이므로 정확히 구분해 두어야 합니다.

| 값 | 동작 | 적합한 경우 |
| --- | --- | --- |
| `cover` | 비율을 유지하며 영역을 가득 채웁니다. 넘치는 부분은 잘립니다 | 배경 사진, 히어로 영역 |
| `contain` | 비율을 유지하며 이미지 전체가 들어가게 축소합니다. 여백이 남습니다 | 로고, 제품 이미지 |

```css
.hero {
  height: 400px;
  background-image: url("img/hero.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

### `background-attachment`

스크롤할 때 배경이 함께 움직일지 지정합니다.

```css
background-attachment: scroll;   /* 요소와 함께 움직입니다. 기본값 */
background-attachment: fixed;    /* 뷰포트에 고정됩니다 */
background-attachment: local;    /* 요소의 내용과 함께 스크롤됩니다 */
```

`fixed` 는 배경이 고정된 채 내용만 지나가는 효과를 만듭니다. 다만 모바일 브라우저에서 제대로 동작하지 않는 경우가 많고 스크롤 성능에 영향을 줍니다.

### `background-origin` 과 `background-clip`

```css
background-origin: padding-box;   /* 배경 이미지의 기준점. 기본값 */
background-origin: border-box;
background-origin: content-box;
```

`background-origin` 은 이미지의 시작 위치를, `background-clip` 은 배경이 표시될 범위를 정합니다.

### `background` 단축 속성

```css
/* 순서: color image position / size repeat attachment origin clip */
background: #fff url("img/hero.jpg") center / cover no-repeat;
```

`position` 과 `size` 사이에는 반드시 슬래시를 넣어야 합니다. 순서가 자유로운 편이지만 `size` 는 `position` 뒤에만 올 수 있습니다.

단축 속성을 쓰면 지정하지 않은 배경 관련 속성이 모두 초기값으로 되돌아갑니다.

```css
.box {
  background-color: red;
  background: url("bg.png");   /* background-color 가 transparent 로 되돌아갑니다 */
}
```

### 여러 배경 겹치기

쉼표로 구분해 여러 배경을 지정할 수 있습니다. 먼저 쓴 것이 위에 옵니다. `background-color` 는 항상 가장 아래에 놓이며 하나만 지정할 수 있습니다.

```css
.multi {
  background:
    url("img/logo.png") no-repeat right 20px top 20px / 80px auto,
    linear-gradient(rgb(0 0 0 / 40%), rgb(0 0 0 / 40%)),
    url("img/photo.jpg") center / cover no-repeat;
  background-color: #333;
}
```

위 예시에서 로고가 가장 위, 검은 반투명 층이 가운데, 사진이 가장 아래에 표시됩니다. 사진 위에 어두운 층을 덧씌워 글자가 잘 보이게 만드는 방법으로 자주 쓰입니다.

## 그라디언트

그라디언트는 이미지로 취급되므로 `background-image` 자리에 들어갑니다.

### `linear-gradient` 선형 그라디언트

```css
/* 위에서 아래로. 기본 방향입니다 */
background: linear-gradient(#06c, #0c6);

/* 방향 지정 */
background: linear-gradient(to right, #06c, #0c6);
background: linear-gradient(to bottom right, #06c, #0c6);
background: linear-gradient(45deg, #06c, #0c6);

/* 색을 세 개 이상 지정 */
background: linear-gradient(to right, #f00, #ff0, #0f0);

/* 색이 바뀌는 위치를 지정 */
background: linear-gradient(to right, #06c 0%, #06c 30%, #0c6 70%, #0c6 100%);

/* 경계를 뚜렷하게 만들어 줄무늬를 만듭니다 */
background: linear-gradient(to right, #06c 50%, #0c6 50%);
```

각도는 `0deg` 가 아래에서 위 방향이고 시계 방향으로 증가합니다. `90deg` 는 왼쪽에서 오른쪽입니다.

### `radial-gradient` 원형 그라디언트

```css
background: radial-gradient(#fff, #06c);
background: radial-gradient(circle, #fff, #06c);
background: radial-gradient(circle at top left, #fff, #06c);
background: radial-gradient(ellipse 200px 100px at center, #fff, #06c);
```

### `conic-gradient` 원뿔형 그라디언트

중심점을 기준으로 각도에 따라 색이 변합니다. 원형 차트를 만들 때 쓰입니다.

```css
background: conic-gradient(#06c 0deg 120deg, #0c6 120deg 200deg, #fc0 200deg 360deg);

/* 원형 진행률 표시 */
.progress {
  width: 100px; height: 100px;
  border-radius: 50%;
  background: conic-gradient(#06c 0% 70%, #e5e7eb 70% 100%);
}
```

### 반복 그라디언트

```css
background: repeating-linear-gradient(
  45deg,
  #f5f5f5 0px, #f5f5f5 10px,
  #e5e5e5 10px, #e5e5e5 20px
);
```

사선 줄무늬 패턴을 이미지 파일 없이 만들 수 있습니다.

## 그림자

### `box-shadow`

```css
/* 가로 오프셋, 세로 오프셋, 흐림 반경, 번짐 반경, 색상 */
box-shadow: 0 2px 4px rgb(0 0 0 / 10%);
box-shadow: 0 4px 12px 2px rgb(0 0 0 / 15%);

/* 안쪽 그림자 */
box-shadow: inset 0 2px 4px rgb(0 0 0 / 20%);

/* 여러 개를 겹칩니다. 먼저 쓴 것이 위에 옵니다 */
box-shadow:
  0 1px 2px rgb(0 0 0 / 6%),
  0 4px 12px rgb(0 0 0 / 10%);

/* 흐림 없이 테두리처럼 사용 */
box-shadow: 0 0 0 3px #06c;
```

| 값 | 설명 |
| --- | --- |
| 가로 오프셋 | 양수면 오른쪽, 음수면 왼쪽으로 이동합니다 |
| 세로 오프셋 | 양수면 아래, 음수면 위로 이동합니다 |
| 흐림 반경 | 클수록 부드럽게 번집니다. 음수는 불가능합니다 |
| 번짐 반경 | 그림자의 크기를 키우거나 줄입니다. 생략할 수 있습니다 |
| 색상 | 생략하면 글자 색을 사용합니다 |

`box-shadow` 는 레이아웃에 영향을 주지 않습니다. 그림자가 다른 요소를 밀어내지 않습니다.

자연스러운 그림자를 만들려면 여러 층을 겹치고 투명도를 낮게 유지하는 편이 좋습니다.

```css
.card {
  box-shadow:
    0 1px 2px rgb(0 0 0 / 4%),
    0 2px 8px rgb(0 0 0 / 6%),
    0 8px 24px rgb(0 0 0 / 8%);
}
```

`border-radius` 가 적용된 요소의 그림자는 자동으로 둥근 모양을 따릅니다.

### `text-shadow`

글자에 그림자를 넣습니다. 번짐 반경이 없다는 점만 다릅니다.

```css
text-shadow: 1px 1px 2px rgb(0 0 0 / 30%);
```

### `filter: drop-shadow()`

`box-shadow` 는 사각형 박스를 기준으로 그림자를 그리지만, `drop-shadow()` 는 **실제 그려진 모양**을 따라 그림자를 만듭니다. 투명 배경을 가진 PNG 이미지나 SVG 아이콘에 적합합니다.

```css
.icon {
  filter: drop-shadow(0 2px 4px rgb(0 0 0 / 30%));
}
```

## 투명도

### `opacity`

요소 전체의 불투명도를 지정합니다. 0(완전 투명)부터 1(완전 불투명)까지입니다.

```css
opacity: 0.5;
```

자손 요소까지 모두 반투명해지며, 자손에 `opacity: 1` 을 지정해도 되돌릴 수 없습니다.

배경만 반투명하게 만들려면 `rgba()` 나 `hsl(... / ...)` 를 사용해야 합니다.

```css
/* 배경만 반투명. 글자는 선명합니다 */
.overlay { background: rgb(0 0 0 / 60%); color: #fff; }

/* 요소 전체가 반투명 */
.disabled { opacity: 0.5; }
```

`opacity` 가 1 보다 작은 요소는 새로운 쌓임 맥락(stacking context)을 만듭니다. 이로 인해 `z-index` 가 예상과 다르게 동작할 수 있습니다. 자세한 내용은 [17. position 과 쌓임 맥락](17-CSS-Position-and-Z-Index) 에서 다룹니다.

### `visibility`

```css
visibility: hidden;    /* 보이지 않지만 공간은 차지합니다 */
visibility: visible;
```

`display: none` 과의 차이는 공간을 차지하는지 여부입니다.

| 속성 | 화면 표시 | 공간 차지 | 전환 효과 | 보조 기술 |
| --- | --- | --- | --- | --- |
| `display: none` | 안 보임 | 안 함 | 불가능 | 읽지 않음 |
| `visibility: hidden` | 안 보임 | 함 | 가능 | 읽지 않음 |
| `opacity: 0` | 안 보임 | 함 | 가능 | 읽음, 클릭도 됨 |

`opacity: 0` 으로 숨긴 요소는 여전히 클릭할 수 있고 Tab 으로 도달할 수 있습니다. 완전히 숨기려면 `pointer-events: none` 과 `visibility: hidden` 을 함께 지정해야 합니다.

## `filter` 와 `backdrop-filter`

### `filter`

요소 자체에 시각 효과를 적용합니다.

```css
filter: blur(4px);
filter: brightness(1.2);      /* 1 보다 크면 밝게 */
filter: contrast(1.5);
filter: grayscale(100%);      /* 흑백 */
filter: sepia(60%);
filter: saturate(2);          /* 채도 */
filter: hue-rotate(90deg);    /* 색상 회전 */
filter: invert(100%);         /* 색 반전 */
filter: opacity(50%);
filter: drop-shadow(0 2px 4px rgb(0 0 0 / 30%));

/* 여러 개를 순서대로 적용합니다 */
filter: grayscale(100%) blur(2px);
```

마우스를 올렸을 때 흑백 이미지를 원래 색으로 되돌리는 효과에 자주 쓰입니다.

```css
.thumb img {
  filter: grayscale(100%);
  transition: filter 0.3s;
}
.thumb:hover img {
  filter: grayscale(0);
}
```

### `backdrop-filter`

요소 **뒤에 있는 배경**에 효과를 적용합니다. 반투명한 유리 같은 표현에 쓰입니다.

```css
.glass {
  background: rgb(255 255 255 / 20%);
  backdrop-filter: blur(12px);
  border: 1px solid rgb(255 255 255 / 30%);
  border-radius: 12px;
}
```

배경이 반투명해야 효과가 보입니다. 불투명한 배경색을 지정하면 뒤가 가려져 흐림 효과가 나타나지 않습니다.

## `mix-blend-mode` 와 `background-blend-mode`

두 층의 색을 섞는 방식을 지정합니다.

```css
/* 요소와 그 아래 내용을 섞습니다 */
.title { mix-blend-mode: difference; color: #fff; }

/* 하나의 요소 안에서 배경 층끼리 섞습니다 */
.hero {
  background: url("photo.jpg") center / cover, #06c;
  background-blend-mode: multiply;
}
```

값으로는 `multiply`, `screen`, `overlay`, `darken`, `lighten`, `difference` 등이 있습니다. 이미지 편집 프로그램의 레이어 혼합 모드와 같은 개념입니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>배경과 그림자</title>
  <style>
    * { box-sizing: border-box; }
    body {
      font-family: "Noto Sans KR", sans-serif;
      margin: 0;
      line-height: 1.7;
      color: #1f2937;
    }
    .container { max-width: 800px; margin-inline: auto; padding: 0 20px 60px; }
    h2 { margin-top: 48px; }

    /* 사진 위에 어두운 층을 덧씌운 히어로 영역 */
    .hero {
      height: 320px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      text-align: center;
      background:
        linear-gradient(rgb(0 0 0 / 45%), rgb(0 0 0 / 65%)),
        url("https://picsum.photos/1200/600") center / cover no-repeat;
    }
    .hero h1 {
      font-size: clamp(1.75rem, 1rem + 3vw, 3rem);
      text-shadow: 0 2px 8px rgb(0 0 0 / 50%);
      margin: 0;
    }

    /* 그라디언트 글자 */
    .gradient-text {
      font-size: 2rem;
      font-weight: 700;
      background: linear-gradient(90deg, #1a4f8a, #0ea5e9);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      display: inline-block;
    }

    /* 여러 층을 겹친 자연스러운 그림자 */
    .card {
      background: #fff;
      border-radius: 12px;
      padding: 24px;
      margin-bottom: 20px;
      box-shadow:
        0 1px 2px rgb(0 0 0 / 4%),
        0 2px 8px rgb(0 0 0 / 6%),
        0 8px 24px rgb(0 0 0 / 8%);
      transition: box-shadow 0.25s, transform 0.25s;
    }
    .card:hover {
      transform: translateY(-2px);
      box-shadow:
        0 2px 4px rgb(0 0 0 / 6%),
        0 8px 20px rgb(0 0 0 / 10%),
        0 16px 40px rgb(0 0 0 / 12%);
    }

    /* 안쪽 그림자 */
    .inset {
      background: #f3f4f6;
      border-radius: 8px;
      padding: 16px;
      box-shadow: inset 0 2px 6px rgb(0 0 0 / 12%);
    }

    /* 사선 줄무늬 패턴 */
    .stripes {
      height: 80px;
      border-radius: 8px;
      background: repeating-linear-gradient(
        45deg,
        #e0f2fe 0px, #e0f2fe 12px,
        #bae6fd 12px, #bae6fd 24px
      );
    }

    /* 원뿔형 그라디언트로 만든 진행률 표시 */
    .donut {
      width: 120px; height: 120px;
      border-radius: 50%;
      background: conic-gradient(#1a4f8a 0% 68%, #e5e7eb 68% 100%);
      display: grid;
      place-items: center;
      position: relative;
    }
    .donut::after {
      content: "68%";
      width: 84px; height: 84px;
      background: #fff;
      border-radius: 50%;
      display: grid;
      place-items: center;
      font-weight: 700;
    }

    /* 유리 효과 */
    .glass-wrap {
      background: url("https://picsum.photos/800/400") center / cover;
      padding: 40px;
      border-radius: 12px;
    }
    .glass {
      background: rgb(255 255 255 / 18%);
      backdrop-filter: blur(14px);
      border: 1px solid rgb(255 255 255 / 35%);
      border-radius: 12px;
      padding: 24px;
      color: #fff;
    }

    /* 흑백에서 컬러로 */
    .thumb img {
      width: 160px;
      border-radius: 8px;
      filter: grayscale(100%);
      transition: filter 0.3s;
      display: block;
    }
    .thumb:hover img { filter: grayscale(0); }
  </style>
</head>
<body>
  <div class="hero">
    <h1>배경과 그림자</h1>
  </div>

  <div class="container">
    <h2>그라디언트 글자</h2>
    <p><span class="gradient-text">Gradient Text</span></p>

    <h2>카드 그림자</h2>
    <div class="card">
      <h3>여러 층을 겹친 그림자</h3>
      <p>마우스를 올리면 그림자가 깊어지고 카드가 살짝 떠오릅니다.</p>
    </div>
    <div class="inset">안쪽 그림자를 적용한 영역입니다.</div>

    <h2>줄무늬 패턴</h2>
    <div class="stripes"></div>

    <h2>원형 진행률</h2>
    <div class="donut"></div>

    <h2>유리 효과</h2>
    <div class="glass-wrap">
      <div class="glass">
        <h3>backdrop-filter</h3>
        <p>뒤에 있는 배경 이미지가 흐려져 보입니다.</p>
      </div>
    </div>

    <h2>필터</h2>
    <a class="thumb" href="#"><img src="https://picsum.photos/320/200" alt="예시 사진"></a>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`background` 단축 속성이 앞서 지정한 `background-color` 를 지웁니다.** 단축 속성을 먼저 쓰고 개별 속성을 나중에 쓰시기 바랍니다.
2. **`background-size` 를 `background-position` 앞에 씁니다.** 슬래시로 구분해 `position / size` 순서로 써야 합니다.
3. **`cover` 와 `contain` 을 혼동합니다.** 잘려도 채우려면 `cover`, 전체가 보여야 하면 `contain` 입니다.
4. **배경 이미지의 경로를 CSS 파일 기준이 아니라 HTML 기준으로 씁니다.** `url()` 의 상대 경로는 **CSS 파일의 위치**를 기준으로 계산됩니다.
5. **`opacity` 로 배경만 투명하게 만들려 합니다.** 자손까지 흐려집니다.
6. **`backdrop-filter` 를 지정했는데 효과가 보이지 않습니다.** 배경색이 불투명하면 뒤가 가려집니다.
7. **그림자를 하나만 진하게 넣습니다.** 여러 층을 옅게 겹치는 편이 자연스럽습니다.
8. **`opacity: 0` 으로 숨긴 요소가 클릭됩니다.** `pointer-events: none` 을 함께 지정해야 합니다.

## 연습 과제

1. 배경 사진 위에 `linear-gradient` 로 어두운 층을 덧씌워 흰 글자가 잘 보이는 히어로 영역을 만드시기 바랍니다.
2. 같은 이미지를 `cover` 와 `contain` 으로 각각 지정하고 창 크기를 바꿔 가며 차이를 관찰하시기 바랍니다.
3. `repeating-linear-gradient` 로 사선 줄무늬 배경을 만드시기 바랍니다.
4. `conic-gradient` 로 임의의 비율을 표시하는 원형 차트를 만드시기 바랍니다.
5. 카드에 그림자를 한 층만 넣은 것과 세 층을 겹친 것을 나란히 놓고 비교하시기 바랍니다.
6. `filter: grayscale(100%)` 를 적용한 이미지에 마우스를 올리면 원래 색으로 돌아오게 만드시기 바랍니다.
7. `background-clip: text` 로 그라디언트 제목을 만드시기 바랍니다.

## 관련 페이지

- [12. 단위와 색상](12-CSS-Units-and-Colors)
- [13. 박스 모델](13-CSS-Box-Model)
- [22. transition, transform, animation](22-CSS-Transition-Transform-Animation)
