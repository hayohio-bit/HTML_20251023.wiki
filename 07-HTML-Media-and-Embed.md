# 07. 멀티미디어와 임베드

이 페이지에서는 소리와 영상을 재생하는 태그, 다른 문서를 페이지 안에 넣는 태그, 그리고 그림을 그리는 SVG 와 canvas 를 다룹니다.

## `<audio>` 소리 재생

```html
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
  <source src="music.ogg" type="audio/ogg">
  이 브라우저는 오디오 재생을 지원하지 않습니다.
</audio>
```

여는 태그와 닫는 태그 사이의 글자는 `<audio>` 를 지원하지 않는 환경에서만 표시됩니다.

| 속성 | 설명 |
| --- | --- |
| `src` | 재생할 파일 경로입니다. `<source>` 를 쓰면 생략합니다 |
| `controls` | 재생 버튼, 볼륨 등 기본 조작 화면을 표시합니다 |
| `autoplay` | 자동 재생합니다 |
| `loop` | 끝나면 처음부터 다시 재생합니다 |
| `muted` | 음소거 상태로 시작합니다 |
| `preload` | 미리 불러올 범위를 지정합니다 |

`preload` 의 값은 세 가지입니다.

| 값 | 동작 |
| --- | --- |
| `none` | 재생 전까지 아무것도 내려받지 않습니다 |
| `metadata` | 길이와 형식 정보만 내려받습니다 |
| `auto` | 파일 전체를 미리 내려받습니다 |

`controls` 를 지정하지 않으면 조작 화면이 표시되지 않습니다. 이 경우 JavaScript 로 재생을 제어해야 하며, 사용자가 소리를 멈출 방법이 없는 상태로 두면 안 됩니다.

### 자동 재생의 제약

현재 대부분의 브라우저는 소리가 나는 자동 재생을 차단합니다. 사용자가 페이지와 상호작용하기 전에 갑자기 소리가 나는 상황을 막기 위한 정책입니다. 자동 재생이 필요하다면 `muted` 를 함께 지정해야 합니다.

```html
<audio src="bgm.mp3" autoplay muted loop></audio>
```

## `<video>` 영상 재생

```html
<video controls width="640" height="360" poster="thumbnail.jpg">
  <source src="movie.mp4" type="video/mp4">
  <source src="movie.webm" type="video/webm">
  <track kind="captions" src="captions-ko.vtt" srclang="ko" label="한국어" default>
  이 브라우저는 비디오 재생을 지원하지 않습니다.
</video>
```

`<audio>` 의 속성을 모두 사용할 수 있고 다음 속성이 추가됩니다.

| 속성 | 설명 |
| --- | --- |
| `poster` | 재생 전에 표시할 이미지입니다 |
| `width` / `height` | 표시 크기입니다 |
| `playsinline` | 모바일에서 전체 화면으로 전환하지 않고 그 자리에서 재생합니다 |

### 형식 선택

| 형식 | 특징 |
| --- | --- |
| MP4 (H.264) | 호환성이 가장 넓습니다 |
| WebM (VP9) | 같은 화질에서 용량이 작습니다 |
| Ogg (Theora) | 오래된 형식이며 현재는 거의 쓰이지 않습니다 |

`<source>` 를 여러 개 나열하면 브라우저가 위에서부터 확인해 재생 가능한 첫 번째 파일을 사용합니다. 실무에서는 MP4 하나만 제공해도 대부분의 환경을 지원할 수 있습니다.

### `<track>` 자막

```html
<track kind="captions" src="ko.vtt" srclang="ko" label="한국어" default>
<track kind="subtitles" src="en.vtt" srclang="en" label="English">
```

| `kind` 값 | 용도 |
| --- | --- |
| `captions` | 대사와 함께 음향 정보까지 포함한 자막입니다. 청각장애인용입니다 |
| `subtitles` | 다른 언어로 옮긴 자막입니다 |
| `descriptions` | 화면 내용을 설명하는 음성 해설용 텍스트입니다 |
| `chapters` | 장 구분입니다 |

자막 파일은 WebVTT 형식(`.vtt`)으로 작성합니다.

```
WEBVTT

00:00:01.000 --> 00:00:04.000
안녕하세요. HTML 강의를 시작하겠습니다.

00:00:04.500 --> 00:00:08.000
오늘은 멀티미디어 태그를 다룹니다.
```

영상에 음성이 포함되어 있다면 자막을 제공하는 편이 좋습니다. 청각장애인뿐 아니라 소리를 켤 수 없는 환경에 있는 사용자에게도 도움이 됩니다.

### 반응형 영상

```css
video {
  max-width: 100%;
  height: auto;
}
```

`aspect-ratio` 를 쓰면 비율을 고정할 수 있습니다.

```css
video {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## `<iframe>` 다른 문서 삽입

현재 페이지 안에 별도의 HTML 문서를 표시합니다. 유튜브 영상, 지도, 외부 위젯을 넣을 때 사용합니다.

```html
<iframe src="https://www.youtube.com/embed/VIDEO_ID"
        width="560" height="315"
        title="강의 영상"
        frameborder="0"
        allow="accelerometer; autoplay; encrypted-media; picture-in-picture"
        allowfullscreen>
</iframe>
```

| 속성 | 설명 |
| --- | --- |
| `src` | 표시할 문서의 주소 |
| `title` | 프레임의 내용을 설명합니다. 접근성을 위해 필수적으로 지정합니다 |
| `width` / `height` | 크기 |
| `loading` | `lazy` 를 지정하면 화면에 보일 때 불러옵니다 |
| `allow` | 허용할 기능을 나열합니다 |
| `sandbox` | 제한을 걸어 안전하게 실행합니다 |
| `allowfullscreen` | 전체 화면 전환을 허용합니다 |
| `referrerpolicy` | 참조 정보 전달 방식을 지정합니다 |

`title` 속성은 반드시 지정하시기 바랍니다. 스크린 리더 사용자는 프레임 목록에서 이 값으로 각 프레임을 구분합니다. 값이 없으면 무엇이 들어 있는 프레임인지 알 수 없습니다.

### `sandbox` 로 권한 제한

외부에서 가져온 문서에 제한을 걸 수 있습니다. `sandbox` 를 값 없이 지정하면 모든 권한이 차단되고, 필요한 권한만 값으로 나열해 되돌립니다.

```html
<iframe src="widget.html" sandbox="allow-scripts allow-same-origin" title="위젯"></iframe>
```

| 값 | 허용하는 것 |
| --- | --- |
| `allow-scripts` | JavaScript 실행 |
| `allow-same-origin` | 같은 출처로 취급 |
| `allow-forms` | 폼 전송 |
| `allow-popups` | 새 창 열기 |
| `allow-top-navigation` | 최상위 페이지 이동 |

`allow-scripts` 와 `allow-same-origin` 을 동시에 허용하면 샌드박스가 사실상 무력화될 수 있습니다. 신뢰할 수 없는 콘텐츠에는 두 값을 함께 지정하지 않는 편이 안전합니다.

### iframe 사용 시 유의점

`iframe` 안의 문서는 별도의 페이지이므로 부모 페이지의 CSS 가 적용되지 않습니다. 검색 엔진은 `iframe` 안의 내용을 부모 페이지의 내용으로 취급하지 않습니다. 페이지 로딩이 느려질 수 있으므로 `loading="lazy"` 를 함께 쓰는 편이 좋습니다.

또한 다른 사이트가 임의로 자신의 페이지를 `iframe` 안에 넣지 못하게 하려면 서버에서 `X-Frame-Options` 또는 `Content-Security-Policy` 의 `frame-ancestors` 헤더를 설정해야 합니다. 이 설정은 HTML 로는 할 수 없습니다.

### 반응형 iframe

`iframe` 은 `width` 와 `height` 가 픽셀로 고정되므로 화면이 좁아지면 넘칩니다. 비율을 유지하며 늘어나게 하려면 다음과 같이 지정합니다.

```css
.embed {
  width: 100%;
  aspect-ratio: 16 / 9;
}
.embed iframe {
  width: 100%;
  height: 100%;
  border: 0;
}
```

```html
<div class="embed">
  <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="강의 영상" allowfullscreen></iframe>
</div>
```

## SVG

SVG(Scalable Vector Graphics)는 도형을 좌표와 수식으로 기술하는 벡터 이미지 형식입니다. 확대해도 계단 현상이 생기지 않고, 파일 크기가 작으며, CSS 와 JavaScript 로 조작할 수 있습니다. 아이콘과 로고에 적합합니다.

### 사용 방법 세 가지

```html
<!-- 1. img 태그로 불러오기: 간단하지만 CSS 로 내부를 바꿀 수 없습니다 -->
<img src="icon.svg" alt="검색" width="24" height="24">

<!-- 2. 배경 이미지로 사용하기 -->
<!-- CSS: .icon { background-image: url("icon.svg"); } -->

<!-- 3. HTML 안에 직접 작성하기(인라인 SVG): CSS 로 색과 크기를 제어할 수 있습니다 -->
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
  <circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="2"/>
  <line x1="16" y1="16" x2="21" y2="21" stroke="currentColor" stroke-width="2"/>
</svg>
```

`currentColor` 는 그 요소에 적용된 `color` 값을 그대로 사용하라는 키워드입니다. 인라인 SVG 에서 이 값을 쓰면 CSS 의 `color` 만 바꿔도 아이콘 색이 함께 바뀝니다.

### viewBox 이해하기

`viewBox="0 0 24 24"` 는 `최소x 최소y 너비 높이` 를 뜻하며, SVG 내부의 좌표계를 정의합니다. 이 좌표계가 `width` 와 `height` 로 지정한 실제 표시 크기에 맞춰 확대 또는 축소됩니다. `viewBox` 가 있어야 크기를 바꿔도 도형이 비율에 맞게 조정됩니다.

### 기본 도형

```html
<svg width="300" height="150" viewBox="0 0 300 150">
  <!-- 사각형 -->
  <rect x="10" y="10" width="80" height="60" fill="#4a90d9" rx="8"/>

  <!-- 원 -->
  <circle cx="140" cy="40" r="30" fill="#e67e22"/>

  <!-- 타원 -->
  <ellipse cx="230" cy="40" rx="45" ry="28" fill="#27ae60"/>

  <!-- 선 -->
  <line x1="10" y1="100" x2="290" y2="100" stroke="#333" stroke-width="2"/>

  <!-- 다각형 -->
  <polygon points="20,140 50,110 80,140" fill="#8e44ad"/>

  <!-- 곡선을 포함한 임의의 경로 -->
  <path d="M 120 140 Q 160 100 200 140" stroke="#c0392b" stroke-width="3" fill="none"/>

  <!-- 텍스트 -->
  <text x="220" y="140" font-size="14" fill="#333">SVG</text>
</svg>
```

### SVG 의 접근성

```html
<!-- 의미 있는 아이콘: 제목을 넣고 role 을 지정합니다 -->
<svg role="img" aria-labelledby="svg-title" viewBox="0 0 24 24">
  <title id="svg-title">경고</title>
  <path d="..."/>
</svg>

<!-- 장식용 아이콘: 보조 기술이 건너뛰게 합니다 -->
<svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">
  <path d="..."/>
</svg>
```

버튼 안의 아이콘처럼 옆에 글자가 함께 있다면 아이콘은 `aria-hidden="true"` 로 처리하는 편이 좋습니다. 같은 내용을 두 번 읽지 않게 됩니다.

## `<canvas>`

JavaScript 로 그림을 그리는 영역입니다. SVG 와 달리 픽셀 단위로 그리며, 그려진 결과는 개별 도형으로 남지 않습니다.

```html
<canvas id="myCanvas" width="300" height="150">
  이 브라우저는 canvas 를 지원하지 않습니다.
</canvas>

<script>
  const canvas = document.getElementById('myCanvas');
  const ctx = canvas.getContext('2d');

  ctx.fillStyle = '#4a90d9';
  ctx.fillRect(20, 20, 100, 60);

  ctx.beginPath();
  ctx.arc(200, 50, 30, 0, Math.PI * 2);
  ctx.fillStyle = '#e67e22';
  ctx.fill();
</script>
```

`width` 와 `height` 는 반드시 HTML 속성으로 지정해야 합니다. CSS 로만 크기를 지정하면 300×150 짜리 그림이 늘어나면서 흐려집니다.

### SVG 와 canvas 의 비교

| 항목 | SVG | canvas |
| --- | --- | --- |
| 방식 | 벡터, 각 도형이 DOM 요소 | 비트맵, 픽셀에 직접 그림 |
| 확대 | 깨지지 않습니다 | 흐려집니다 |
| CSS 적용 | 가능합니다 | 불가능합니다 |
| 개별 도형 조작 | 가능합니다 | 불가능합니다. 전체를 다시 그려야 합니다 |
| 요소가 많을 때 | 느려집니다 | 유리합니다 |
| 적합한 용도 | 아이콘, 로고, 차트 | 게임, 실시간 그래픽, 이미지 처리 |

## `<embed>` 와 `<object>`

외부 자원을 삽입하는 오래된 방식입니다. 과거에는 Flash 를 넣는 데 사용했으나 현재는 PDF 표시 정도에만 제한적으로 쓰입니다.

```html
<object data="document.pdf" type="application/pdf" width="600" height="400">
  <p><a href="document.pdf">PDF 파일 내려받기</a></p>
</object>
```

`<object>` 는 내용 부분에 대체 표시를 넣을 수 있지만 `<embed>` 는 빈 요소라 대체 내용을 넣을 수 없습니다. 새로 작성하는 코드에서는 `<iframe>` 이나 링크를 사용하는 편이 낫습니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>멀티미디어 예시</title>
  <style>
    body { font-family: sans-serif; max-width: 800px; margin: 40px auto; padding: 0 20px; }
    video, audio { width: 100%; }
    .embed { width: 100%; aspect-ratio: 16 / 9; margin: 16px 0; }
    .embed iframe { width: 100%; height: 100%; border: 0; }
    .icon-btn { display: inline-flex; align-items: center; gap: 6px;
                padding: 8px 14px; border: 1px solid #ccc; background: #fff;
                border-radius: 6px; cursor: pointer; color: #333; }
    .icon-btn:hover { color: #0066cc; }
  </style>
</head>
<body>
  <h1>멀티미디어 요소 모음</h1>

  <h2>영상</h2>
  <video controls poster="img/poster.jpg" preload="metadata" playsinline>
    <source src="media/lecture.mp4" type="video/mp4">
    <track kind="captions" src="media/lecture-ko.vtt" srclang="ko" label="한국어" default>
    이 브라우저는 비디오 태그를 지원하지 않습니다.
  </video>

  <h2>소리</h2>
  <audio controls preload="none">
    <source src="media/sample.mp3" type="audio/mpeg">
    이 브라우저는 오디오 태그를 지원하지 않습니다.
  </audio>

  <h2>외부 영상 삽입</h2>
  <div class="embed">
    <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ"
            title="HTML 기초 강의 영상"
            loading="lazy"
            allow="accelerometer; encrypted-media; picture-in-picture"
            allowfullscreen></iframe>
  </div>

  <h2>SVG 아이콘 버튼</h2>
  <button class="icon-btn">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true" focusable="false">
      <circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="2"/>
      <line x1="16" y1="16" x2="21" y2="21" stroke="currentColor" stroke-width="2"/>
    </svg>
    검색
  </button>

  <h2>canvas 로 그린 도형</h2>
  <canvas id="chart" width="300" height="150" style="border:1px solid #eee;">
    막대 그래프를 표시하는 영역입니다.
  </canvas>

  <script>
    const ctx = document.getElementById('chart').getContext('2d');
    const data = [40, 90, 60, 120];
    data.forEach((v, i) => {
      ctx.fillStyle = '#4a90d9';
      ctx.fillRect(30 + i * 60, 140 - v, 40, v);
    });
  </script>
</body>
</html>
```

## 자주 하는 실수

1. **`<iframe>` 에 `title` 을 지정하지 않습니다.** 접근성 검사에서 지적되는 항목입니다.
2. **소리가 나는 자동 재생을 시도합니다.** 브라우저가 차단하므로 `muted` 없이는 동작하지 않습니다.
3. **`<canvas>` 의 크기를 CSS 로만 지정합니다.** 내부 해상도가 기본값 그대로 유지되어 그림이 흐려집니다.
4. **인라인 SVG 에 `viewBox` 를 넣지 않습니다.** 크기를 바꿔도 도형이 따라 확대되지 않습니다.
5. **영상에 자막을 제공하지 않습니다.** 음성 정보를 전달받지 못하는 사용자가 생깁니다.
6. **모든 영상을 `preload="auto"` 로 둡니다.** 페이지 로딩 시 대용량 파일을 미리 내려받아 속도가 느려집니다.
7. **`sandbox="allow-scripts allow-same-origin"` 을 신뢰할 수 없는 문서에 지정합니다.** 제한 효과가 사실상 사라집니다.

## 연습 과제

1. 영상 파일 하나를 `<video controls>` 로 넣고, `poster`, `loop`, `muted` 를 각각 켜고 끄면서 동작 차이를 확인하시기 바랍니다.
2. `.vtt` 자막 파일을 직접 작성해 영상에 연결하고 자막이 표시되는지 확인하시기 바랍니다.
3. 유튜브 영상을 `<iframe>` 으로 삽입한 뒤 `aspect-ratio` 를 적용해 창 크기를 바꿔도 비율이 유지되게 만드시기 바랍니다.
4. 인라인 SVG 로 아이콘을 하나 그리고, CSS 의 `color` 만 바꿔서 아이콘 색이 함께 변하는지 확인하시기 바랍니다.
5. `<canvas>` 에서 `width` 속성을 지우고 CSS 로만 크기를 지정한 뒤, 그림이 어떻게 달라지는지 비교하시기 바랍니다.

## 관련 페이지

- [04. 이미지와 링크](04-HTML-Images-and-Links)
- [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility)
- [23. CSS 변수와 최신 기능](23-CSS-Variables-and-Modern-Features)
