# 04. 이미지와 링크

이 페이지에서는 이미지를 삽입하는 태그와 문서를 서로 연결하는 링크 태그를 다룹니다. 링크로 문서를 연결하는 기능은 HTML 의 이름에 들어 있는 하이퍼텍스트(HyperText)의 본체에 해당합니다.

## 경로 지정 방법

이미지와 링크 모두 다른 파일의 위치를 가리켜야 하므로, 경로를 적는 방법을 먼저 정리합니다. 다음과 같은 폴더 구조를 가정합니다.

```
project/
├── index.html
├── about.html
├── css/
│   └── style.css
├── img/
│   ├── logo.png
│   └── banner.jpg
└── sub/
    └── notice.html
```

### 상대 경로

현재 파일이 있는 위치를 기준으로 경로를 적습니다.

| 표기 | 의미 | 예 |
| --- | --- | --- |
| `파일명` | 같은 폴더 안의 파일 | `index.html` 에서 `about.html` |
| `./파일명` | 같은 폴더 안의 파일(명시적 표기) | `./about.html` |
| `폴더/파일명` | 하위 폴더 안의 파일 | `img/logo.png` |
| `../파일명` | 상위 폴더의 파일 | `sub/notice.html` 에서 `../index.html` |
| `../../파일명` | 두 단계 위 폴더의 파일 | 깊이 중첩된 경우 |

```html
<!-- index.html 에서 작성하는 경우 -->
<img src="img/logo.png" alt="회사 로고">
<a href="sub/notice.html">공지사항</a>

<!-- sub/notice.html 에서 작성하는 경우 -->
<img src="../img/logo.png" alt="회사 로고">
<a href="../index.html">홈으로</a>
```

### 루트 상대 경로

슬래시로 시작하며 사이트의 최상위 폴더를 기준으로 합니다. 현재 파일의 위치와 무관하게 항상 같은 경로를 쓸 수 있어 편리합니다.

```html
<img src="/img/logo.png" alt="회사 로고">
```

주의할 점은 이 방식이 웹 서버 환경에서만 정상 동작한다는 것입니다. 파일을 브라우저에 직접 열었을 때(주소창이 `file:///` 로 시작하는 경우)에는 컴퓨터의 최상위 디렉터리를 가리키므로 이미지가 표시되지 않습니다. 로컬에서 확인하려면 Visual Studio Code 의 Live Server 확장 같은 간이 웹 서버를 사용하시기 바랍니다.

### 절대 경로

`https://` 로 시작하는 전체 주소입니다. 다른 사이트의 자원을 가리킬 때 사용합니다.

```html
<img src="https://example.com/img/logo.png" alt="예시 로고">
```

## 이미지

### `<img>` 기본 사용

빈 요소이며 닫는 태그가 없습니다.

```html
<img src="img/cat.jpg" alt="창가에 앉아 있는 고양이" width="400" height="300">
```

| 속성 | 필수 여부 | 설명 |
| --- | --- | --- |
| `src` | 필수 | 이미지 파일의 경로입니다 |
| `alt` | 필수 | 이미지를 볼 수 없을 때 대신 제공되는 텍스트입니다 |
| `width` | 선택 | 가로 크기(픽셀 단위, 단위 없이 숫자만) |
| `height` | 선택 | 세로 크기 |
| `loading` | 선택 | `lazy` 를 지정하면 화면에 보일 때 불러옵니다 |
| `decoding` | 선택 | `async` 를 지정하면 디코딩을 비동기로 처리합니다 |
| `srcset` | 선택 | 화면 조건별로 다른 이미지를 제공합니다 |
| `sizes` | 선택 | 각 조건에서 이미지가 차지할 너비를 알려 줍니다 |

### alt 속성을 쓰는 방법

`alt` 는 대체 텍스트(alternative text)입니다. 이미지가 로딩되지 않았을 때, 시각장애인이 스크린 리더로 페이지를 읽을 때, 검색 엔진이 이미지의 내용을 파악할 때 사용됩니다.

작성 기준은 다음과 같습니다.

```html
<!-- 정보를 전달하는 이미지: 그 정보를 글로 적습니다 -->
<img src="chart.png" alt="2026년 상반기 매출이 전년 대비 20% 증가한 막대 그래프">

<!-- 링크 안의 이미지: 클릭하면 어디로 가는지 적습니다 -->
<a href="/"><img src="logo.png" alt="예시 주식회사 홈으로"></a>

<!-- 순수 장식용 이미지: 값을 비웁니다. 속성 자체를 지우면 안 됩니다 -->
<img src="divider.png" alt="">
```

`alt="이미지"`, `alt="사진"`, `alt="logo.png"` 처럼 내용을 설명하지 않는 값은 도움이 되지 않습니다. 장식용 이미지에 `alt=""` 를 지정하면 스크린 리더가 그 이미지를 건너뛰므로, 오히려 읽기 흐름이 자연스러워집니다. 반대로 `alt` 속성 자체를 빼면 스크린 리더가 파일 이름을 읽어 주는 경우가 있어 혼란을 줍니다.

### width 와 height 를 지정하는 이유

CSS 로 크기를 조정하더라도 HTML 속성에 원본 크기를 적어 두는 편이 좋습니다. 브라우저가 이미지를 내려받기 전에도 차지할 공간을 미리 확보할 수 있기 때문입니다. 이 값이 없으면 이미지가 로딩되는 순간 아래 내용이 밀려 내려가는 현상이 발생하며, 이를 누적 레이아웃 이동(Cumulative Layout Shift)이라고 부릅니다.

```html
<img src="banner.jpg" alt="여름 세일 안내" width="1200" height="400">
```

```css
img {
  max-width: 100%;   /* 부모보다 커지지 않게 합니다 */
  height: auto;      /* 비율을 유지합니다 */
}
```

### 이미지 형식 선택

| 형식 | 특징 | 적합한 용도 |
| --- | --- | --- |
| JPG | 손실 압축, 투명도 없음 | 사진 |
| PNG | 무손실 압축, 투명도 지원 | 로고, 아이콘, 투명 배경 이미지 |
| GIF | 256색 제한, 애니메이션 지원 | 간단한 움직이는 이미지 |
| SVG | 벡터 형식, 확대해도 깨지지 않음 | 아이콘, 로고, 도형 |
| WebP | JPG 와 PNG 보다 용량이 작음 | 대부분의 웹 이미지 |
| AVIF | WebP 보다 더 작은 용량 | 사진(브라우저 지원 확인 필요) |

### `loading="lazy"` 지연 로딩

화면 밖에 있는 이미지를 나중에 불러옵니다. 이미지가 많은 페이지의 초기 로딩 속도를 줄여 줍니다.

```html
<img src="photo10.jpg" alt="전시 사진 10" loading="lazy">
```

화면 상단에 바로 보이는 이미지에는 지정하지 않아야 합니다. 오히려 표시가 늦어질 수 있습니다.

### `srcset` 과 `sizes` 반응형 이미지

화면 해상도나 너비에 따라 다른 크기의 이미지를 제공합니다. 작은 화면에서 큰 이미지를 내려받는 낭비를 막습니다.

```html
<!-- 화면 밀도에 따라 선택 -->
<img src="logo.png"
     srcset="logo.png 1x, logo@2x.png 2x"
     alt="로고">

<!-- 화면 너비에 따라 선택 -->
<img src="photo-800.jpg"
     srcset="photo-400.jpg 400w,
             photo-800.jpg 800w,
             photo-1600.jpg 1600w"
     sizes="(max-width: 600px) 100vw, 800px"
     alt="풍경 사진">
```

`400w` 는 그 이미지 파일의 실제 가로 픽셀 수를 뜻합니다. `sizes` 는 각 조건에서 이미지가 화면에서 차지할 너비를 브라우저에 알려 주는 정보이며, 브라우저는 두 값을 조합해 가장 적절한 파일을 고릅니다. `srcset` 을 지원하지 않는 환경을 위해 `src` 는 항상 함께 지정합니다.

### `<picture>` 조건별 이미지 교체

형식이 다른 이미지를 제공하거나, 화면 크기에 따라 구도가 다른 이미지로 바꿔야 할 때 사용합니다.

```html
<picture>
  <source srcset="hero.avif" type="image/avif">
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="메인 배너">
</picture>
```

브라우저는 `<source>` 를 위에서부터 확인해 지원하는 첫 번째 형식을 사용하고, 어느 것도 지원하지 않으면 `<img>` 로 넘어갑니다. `<img>` 는 반드시 마지막에 하나 있어야 하며, `alt` 도 `<img>` 에 지정합니다.

화면 크기별로 다른 이미지를 쓰는 방식은 아트 디렉션(art direction)이라고 부릅니다.

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-mobile.jpg">
  <source media="(max-width: 1200px)" srcset="hero-tablet.jpg">
  <img src="hero-desktop.jpg" alt="메인 배너">
</picture>
```

### `<figure>` 와 `<figcaption>`

이미지, 도표, 코드처럼 본문에서 참조되는 독립적인 내용과 그 설명을 묶습니다.

```html
<figure>
  <img src="chart.png" alt="분기별 방문자 수 막대 그래프">
  <figcaption>그림 1. 2026년 분기별 방문자 수</figcaption>
</figure>
```

`figcaption` 은 `figure` 의 첫 번째 자식이거나 마지막 자식이어야 하며, 하나만 넣을 수 있습니다. 하나의 `figure` 안에 이미지 여러 개를 넣고 설명을 하나만 붙이는 방식도 가능합니다.

`alt` 와 `figcaption` 의 역할은 다릅니다. `alt` 는 이미지를 볼 수 없는 사람에게 이미지의 내용을 전달하고, `figcaption` 은 모든 사람에게 보이는 설명입니다. 두 값을 똑같이 적으면 스크린 리더가 같은 내용을 두 번 읽게 되므로 서로 다르게 작성하시기 바랍니다.

## 링크

### `<a>` 기본 사용

anchor 의 약자입니다. `href` 속성에 이동할 주소를 적습니다.

```html
<a href="https://example.com">예시 사이트로 이동</a>
```

| 속성 | 설명 |
| --- | --- |
| `href` | 이동할 주소 |
| `target` | 문서를 어디에 열지 지정 |
| `rel` | 현재 문서와 대상 문서의 관계 |
| `download` | 링크를 열지 않고 내려받게 함 |
| `title` | 마우스를 올렸을 때 표시되는 추가 설명 |

### `target` 속성

| 값 | 동작 |
| --- | --- |
| `_self` | 현재 탭에서 엽니다. 기본값입니다 |
| `_blank` | 새 탭에서 엽니다 |
| `_parent` | 부모 프레임에서 엽니다 |
| `_top` | 최상위 창에서 엽니다 |

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
  새 탭에서 열기
</a>
```

`target="_blank"` 를 쓸 때는 `rel="noopener noreferrer"` 를 함께 지정하는 관행이 있습니다. `noopener` 는 새로 열린 페이지가 JavaScript 의 `window.opener` 로 원래 페이지를 조작하지 못하게 막는 보안 설정이고, `noreferrer` 는 어느 페이지에서 왔는지에 대한 정보를 전달하지 않습니다. 최신 브라우저는 `target="_blank"` 에 `noopener` 를 자동으로 적용하지만, 명시하는 편이 안전합니다.

새 탭으로 여는 링크는 사용자가 예상하지 못한 동작이므로 남용하지 않는 편이 좋습니다. 사용하는 경우 링크 텍스트나 아이콘으로 새 탭에서 열린다는 사실을 알려 주시기 바랍니다.

### 다양한 링크 대상

```html
<!-- 같은 사이트의 다른 문서 -->
<a href="about.html">회사 소개</a>

<!-- 이메일 앱 실행 -->
<a href="mailto:contact@example.com">문의하기</a>
<a href="mailto:contact@example.com?subject=상품 문의&body=안녕하세요">제목이 채워진 문의</a>

<!-- 전화 걸기. 모바일에서 유용합니다 -->
<a href="tel:+82-2-1234-5678">02-1234-5678</a>

<!-- 파일 내려받기 -->
<a href="files/manual.pdf" download>사용 설명서 내려받기</a>
<a href="files/manual.pdf" download="사용설명서_2026.pdf">이름을 바꿔 내려받기</a>
```

`download` 속성은 같은 출처(same origin)의 파일에만 동작합니다. 다른 도메인의 파일에는 브라우저가 무시하고 그냥 엽니다.

### 페이지 안에서 이동하는 앵커 링크

`href` 에 `#` 과 대상 요소의 `id` 를 적으면 그 위치로 스크롤됩니다.

```html
<nav>
  <a href="#intro">소개</a>
  <a href="#features">기능</a>
  <a href="#contact">문의</a>
</nav>

<section id="intro">
  <h2>소개</h2>
</section>
<section id="features">
  <h2>기능</h2>
</section>
<section id="contact">
  <h2>문의</h2>
</section>

<!-- 페이지 맨 위로 -->
<a href="#top">위로</a>
```

`href="#"` 만 쓰면 페이지 최상단으로 이동합니다. 클릭 동작을 JavaScript 로 처리할 목적으로 `href="#"` 를 쓰는 경우가 있으나, 그런 요소는 링크가 아니라 `<button>` 으로 만드는 편이 맞습니다.

부드럽게 스크롤되게 하려면 CSS 한 줄이면 됩니다.

```css
html {
  scroll-behavior: smooth;
}

/* 고정 헤더에 제목이 가리는 문제를 막습니다 */
section {
  scroll-margin-top: 80px;
}
```

### 링크의 상태별 스타일

링크는 상태에 따라 다른 스타일을 지정할 수 있습니다. 작성 순서가 중요하며, link, visited, hover, active 순으로 써야 모든 상태가 의도대로 적용됩니다.

```css
a:link    { color: #0066cc; }   /* 방문하지 않은 링크 */
a:visited { color: #663399; }   /* 방문한 링크 */
a:hover   { color: #004499; text-decoration: underline; }  /* 마우스를 올린 상태 */
a:active  { color: #ff6600; }   /* 누르고 있는 순간 */
a:focus   { outline: 2px solid #0066cc; }  /* 키보드로 이동해 온 상태 */
```

`a:focus` 의 `outline` 을 제거하면 키보드만 사용하는 사람이 현재 위치를 알 수 없게 됩니다. 기본 테두리가 마음에 들지 않는다면 제거하지 말고 다른 표시로 대체하시기 바랍니다.

### 링크 텍스트를 쓰는 방법

링크 텍스트만 읽었을 때 어디로 가는지 알 수 있어야 합니다. 스크린 리더 사용자는 링크 목록만 따로 훑어보는 경우가 많기 때문입니다.

```html
<!-- 권장하지 않는 방식 -->
<p>자세한 내용은 <a href="policy.html">여기</a>를 클릭하세요.</p>

<!-- 권장하는 방식 -->
<p><a href="policy.html">개인정보 처리방침 자세히 보기</a></p>
```

## 이미지 맵

하나의 이미지에서 영역별로 다른 링크를 거는 기능입니다. 사용 빈도는 낮지만 지도나 도면에서 쓰입니다.

```html
<img src="floorplan.png" alt="1층 평면도" usemap="#floor1">

<map name="floor1">
  <area shape="rect" coords="0,0,100,100" href="room-a.html" alt="A 회의실">
  <area shape="circle" coords="200,150,50" href="lobby.html" alt="로비">
  <area shape="poly" coords="300,10,400,80,350,150" href="room-b.html" alt="B 회의실">
</map>
```

`coords` 의 값은 `rect` 의 경우 `왼쪽,위,오른쪽,아래`, `circle` 의 경우 `중심x,중심y,반지름`, `poly` 의 경우 꼭짓점 좌표의 나열입니다. 좌표가 원본 이미지 크기 기준으로 고정되므로 반응형 화면에서는 다루기 어렵습니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>이미지와 링크 예시</title>
  <style>
    html { scroll-behavior: smooth; }
    body { font-family: sans-serif; margin: 0 auto; max-width: 800px; padding: 20px; }
    img { max-width: 100%; height: auto; }
    figure { margin: 24px 0; }
    figcaption { font-size: 14px; color: #666; margin-top: 8px; }
    nav a { margin-right: 12px; }
    section { min-height: 300px; scroll-margin-top: 20px; }
  </style>
</head>
<body>
  <header>
    <a href="index.html"><img src="img/logo.png" alt="예시 주식회사 홈으로" width="160" height="40"></a>
    <nav>
      <a href="#gallery">갤러리</a>
      <a href="#contact">문의</a>
      <a href="https://example.com" target="_blank" rel="noopener noreferrer">외부 사이트</a>
    </nav>
  </header>

  <section id="gallery">
    <h2>갤러리</h2>
    <figure>
      <picture>
        <source media="(max-width: 600px)" srcset="img/hero-mobile.jpg">
        <img src="img/hero.jpg" alt="전시장 내부를 넓게 촬영한 사진" width="800" height="450">
      </picture>
      <figcaption>그림 1. 2026년 봄 기획 전시 전경</figcaption>
    </figure>

    <img src="img/photo2.jpg" alt="관람객이 작품을 감상하는 모습" loading="lazy" width="800" height="450">
  </section>

  <section id="contact">
    <h2>문의</h2>
    <p>전화: <a href="tel:+82-2-1234-5678">02-1234-5678</a></p>
    <p>이메일: <a href="mailto:info@example.com">info@example.com</a></p>
    <p><a href="files/guide.pdf" download>관람 안내문 내려받기</a></p>
  </section>

  <p><a href="#top">맨 위로</a></p>
</body>
</html>
```

## 자주 하는 실수

1. **`alt` 를 빠뜨립니다.** 접근성 검사에서 가장 많이 지적되는 항목입니다. 장식용이라면 `alt=""` 로 비워 두시기 바랍니다.
2. **경로에서 `../` 의 개수를 잘못 셉니다.** 이미지가 표시되지 않을 때는 개발자 도구의 Network 탭에서 실제로 요청한 주소를 확인하시기 바랍니다.
3. **파일 이름의 대소문자를 틀립니다.** Windows 는 대소문자를 구분하지 않지만 대부분의 웹 서버는 구분합니다. 로컬에서는 잘 보이던 이미지가 서버에 올리면 깨지는 원인 중 하나입니다.
4. **루트 상대 경로를 로컬 파일에서 사용합니다.** `file://` 로 열면 동작하지 않습니다.
5. **이미지 원본을 줄이지 않고 CSS 로만 축소합니다.** 화면에는 작게 보여도 원본 용량 전체를 내려받으므로 로딩이 느려집니다.
6. **링크 텍스트를 "여기", "클릭" 으로 씁니다.** 링크만 따로 읽었을 때 목적지를 알 수 없습니다.
7. **`a:focus` 의 `outline` 을 제거합니다.** 키보드 사용자가 현재 위치를 잃습니다.

## 연습 과제

1. `img/` 폴더와 `sub/` 폴더를 만들고, `sub/page.html` 에서 `img/` 안의 이미지를 상대 경로로 불러오시기 바랍니다.
2. 같은 이미지를 `alt` 를 지운 상태와 적절히 작성한 상태로 각각 만든 뒤, 개발자 도구에서 `src` 를 잘못된 경로로 바꿔 두 경우의 표시 차이를 확인하시기 바랍니다.
3. `figure` 와 `figcaption` 으로 사진 세 장에 설명을 붙인 갤러리 페이지를 만드시기 바랍니다.
4. 페이지 안에 세 개의 `section` 을 만들고 상단 메뉴에서 앵커 링크로 이동하게 만든 뒤, `scroll-behavior: smooth` 를 적용해 보시기 바랍니다.
5. `srcset` 으로 화면 너비 600px 이하일 때 다른 이미지가 표시되도록 만들고, 개발자 도구의 반응형 모드에서 실제로 바뀌는지 확인하시기 바랍니다.

## 관련 페이지

- [01. HTML 기초와 문서 구조](01-HTML-Basics)
- [07. 멀티미디어와 임베드](07-HTML-Media-and-Embed)
- [21. 반응형 웹과 미디어 쿼리](21-CSS-Responsive-Web)
