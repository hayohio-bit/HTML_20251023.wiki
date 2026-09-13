# 09. CSS 적용 방법과 기본 문법

이 페이지에서는 CSS 를 HTML 에 연결하는 세 가지 방법과 CSS 코드의 기본 문법을 다룹니다.

## CSS 란 무엇인가

CSS 는 Cascading Style Sheets 의 약자입니다. HTML 이 만든 구조에 색상, 크기, 여백, 배치 같은 시각적 표현을 지정합니다.

이름에 들어 있는 캐스케이딩(cascading)은 "위에서 아래로 흘러내린다" 는 뜻으로, 여러 곳에서 정의된 스타일 규칙이 정해진 우선순위에 따라 하나로 합쳐지는 방식을 가리킵니다. 이 방식 덕분에 전체에 적용되는 기본 스타일을 정해 두고 특정 부분만 다르게 덮어쓰는 작업이 가능합니다. 자세한 내용은 [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity) 에서 다룹니다.

## CSS 를 적용하는 세 가지 방법

### 1. 인라인 스타일

HTML 요소의 `style` 속성에 직접 작성합니다.

```html
<p style="color: blue; font-size: 18px;">파란색 18px 글자</p>
```

적용 범위가 그 요소 하나로 제한됩니다. 명시도가 매우 높아 다른 CSS 로 덮어쓰기 어렵고, 같은 스타일을 여러 요소에 적용할 때 코드가 중복됩니다.

값이 실행 중에 계산되어야 하는 경우(예를 들어 진행률 막대의 너비를 JavaScript 로 지정하는 경우)를 제외하면 사용하지 않는 편이 좋습니다.

### 2. 내부 스타일 시트

`<head>` 안의 `<style>` 요소에 작성합니다. 임베디드(embedded) 방식이라고도 부릅니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>내부 스타일</title>
  <style>
    body {
      font-family: sans-serif;
      margin: 0;
    }
    h1 {
      color: #333;
    }
  </style>
</head>
<body>
  <h1>제목</h1>
</body>
</html>
```

그 문서 안에서만 적용됩니다. 페이지가 하나뿐인 간단한 문서나 학습용 예제에 적합합니다. 여러 페이지에 같은 스타일을 적용해야 한다면 파일마다 같은 코드를 복사해야 하므로 유지 보수가 어려워집니다.

### 3. 외부 스타일 시트

별도의 `.css` 파일에 작성하고 `<link>` 로 연결합니다. 실무에서 사용하는 방식입니다.

```html
<head>
  <link rel="stylesheet" href="css/style.css">
</head>
```

```css
/* css/style.css */
body {
  font-family: sans-serif;
  margin: 0;
}

h1 {
  color: #333;
}
```

장점은 다음과 같습니다. 여러 HTML 파일이 같은 CSS 파일을 공유하므로 한 곳만 수정하면 전체에 반영됩니다. 브라우저가 CSS 파일을 캐시에 저장하므로 두 번째 페이지부터는 다시 내려받지 않아 로딩이 빨라집니다. 구조와 표현이 파일 단위로 분리되어 코드를 읽기 쉬워집니다.

`<link>` 태그의 속성은 다음과 같습니다.

| 속성 | 값 | 설명 |
| --- | --- | --- |
| `rel` | `stylesheet` | 연결하는 자원의 관계입니다. 필수입니다 |
| `href` | 경로 | CSS 파일의 위치입니다 |
| `media` | `screen`, `print` 등 | 이 스타일을 적용할 매체입니다 |

```html
<!-- 화면용과 인쇄용 스타일을 분리합니다 -->
<link rel="stylesheet" href="css/screen.css" media="screen">
<link rel="stylesheet" href="css/print.css" media="print">
```

### `@import` 로 다른 CSS 불러오기

CSS 파일 안에서 다른 CSS 파일을 불러올 수 있습니다.

```css
@import url("reset.css");
@import url("layout.css");

body { ... }
```

`@import` 는 반드시 CSS 파일의 맨 위, 다른 규칙보다 앞에 와야 합니다. 다만 브라우저가 첫 번째 파일을 다 읽은 뒤에야 두 번째 파일을 요청하므로 로딩이 순차적으로 진행되어 느려집니다. `<link>` 는 여러 파일을 동시에 내려받으므로 성능 면에서 유리합니다. 실무에서는 `@import` 대신 `<link>` 를 여러 개 쓰거나, Sass 같은 도구로 파일을 하나로 합쳐서 배포합니다.

### 세 방법의 우선순위

같은 요소에 같은 속성이 여러 곳에서 지정되면 다음 순서로 적용됩니다.

1. 인라인 스타일(`style` 속성)
2. 내부 스타일 시트와 외부 스타일 시트 가운데 **나중에 선언된 것**

내부와 외부 사이에 고정된 우선순위가 있는 것이 아니라 문서에서 나중에 나온 쪽이 이깁니다. `<style>` 을 `<link>` 보다 위에 두면 `<link>` 의 규칙이 나중에 적용됩니다.

```html
<head>
  <style>
    p { color: red; }
  </style>
  <link rel="stylesheet" href="style.css">  <!-- 여기에 p { color: blue; } 가 있으면 파란색이 적용됩니다 -->
</head>
```

## CSS 의 기본 문법

```css
선택자 {
  속성: 값;
  속성: 값;
}
```

```css
h1 {
  color: #333333;
  font-size: 32px;
  margin-bottom: 16px;
}
```

각 부분의 이름은 다음과 같습니다.

- **선택자(selector)**: 스타일을 적용할 대상입니다. 위 예시의 `h1` 입니다.
- **선언 블록(declaration block)**: 중괄호로 감싼 부분 전체입니다.
- **선언(declaration)**: `속성: 값;` 한 줄입니다.
- **속성(property)**: 무엇을 바꿀지 지정합니다. `color`, `font-size` 등입니다.
- **값(value)**: 어떻게 바꿀지 지정합니다.

### 작성 규칙

- 속성과 값 사이는 콜론으로 구분합니다.
- 각 선언은 세미콜론으로 끝냅니다. 마지막 선언의 세미콜론은 생략할 수 있지만, 나중에 줄을 추가할 때 빠뜨리기 쉬우므로 항상 붙이는 편이 좋습니다.
- 대소문자를 구분하지 않습니다. 다만 관례상 모두 소문자로 씁니다. 예외적으로 `font-family` 의 글꼴 이름처럼 값 자체가 고유명사인 경우에는 원래 표기를 따릅니다.
- 공백과 줄바꿈은 자유롭게 쓸 수 있습니다.

### 여러 선택자에 같은 스타일 적용

쉼표로 구분해 나열합니다.

```css
h1, h2, h3 {
  font-family: "Noto Sans KR", sans-serif;
  color: #222;
}
```

쉼표를 빠뜨리면 전혀 다른 의미가 됩니다. `h1 h2` 는 "h1 안에 있는 h2" 를 뜻하는 자손 선택자입니다.

### 주석

```css
/* 한 줄 주석 */

/*
  여러 줄에 걸친
  주석입니다
*/

.header {
  color: red;   /* 선언 뒤에도 쓸 수 있습니다 */
}
```

CSS 에는 `//` 형태의 한 줄 주석이 없습니다. `//` 로 시작하는 줄은 오류로 처리되며, 그 줄 이후의 선언까지 무시될 수 있습니다. Sass 에서는 `//` 를 쓸 수 있으나 컴파일된 CSS 에는 남지 않습니다.

주석으로 코드를 임시 비활성화할 때 주의할 점이 있습니다. CSS 주석은 중첩할 수 없습니다. 주석 안에 `*/` 가 들어 있으면 그 지점에서 주석이 끝나 버립니다.

## 값의 표기 방법

### 여러 값을 나열하는 경우

```css
/* 공백으로 구분: 서로 다른 의미의 값들 */
margin: 10px 20px;
border: 1px solid #ccc;
font: bold 16px/1.5 sans-serif;

/* 쉼표로 구분: 같은 종류의 값 목록 */
font-family: "Noto Sans KR", "Malgun Gothic", sans-serif;
box-shadow: 0 2px 4px rgba(0,0,0,0.1), 0 8px 16px rgba(0,0,0,0.1);
```

### 단축 속성

여러 속성을 하나로 묶어 쓰는 표기입니다.

```css
/* 개별 지정 */
margin-top: 10px;
margin-right: 20px;
margin-bottom: 10px;
margin-left: 20px;

/* 단축 표기 */
margin: 10px 20px;
```

단축 속성을 쓸 때 주의할 점은 **생략한 값이 기본값으로 초기화된다**는 것입니다.

```css
.box {
  background-color: red;
  background: url("bg.png");   /* background-color 가 초기값으로 되돌아갑니다 */
}
```

위 코드에서 `background` 단축 속성이 `background-color` 를 포함하고 있으므로, 값을 지정하지 않은 `background-color` 는 기본값인 `transparent` 가 됩니다. 순서를 반대로 쓰거나 개별 속성만 사용해야 의도한 결과가 나옵니다.

## 기본 스타일과 초기화

브라우저는 CSS 를 하나도 작성하지 않아도 기본 스타일을 적용합니다. `<h1>` 이 크고 굵게 표시되고, `<body>` 에 여백이 있고, 링크가 파란 밑줄로 표시되는 이유가 여기에 있습니다. 이를 사용자 에이전트 스타일 시트(user agent stylesheet)라고 부릅니다.

브라우저마다 기본값이 조금씩 다르므로, 같은 코드가 브라우저별로 다르게 보이는 원인이 됩니다. 이 차이를 없애는 방법이 두 가지 있습니다.

### 리셋(reset)

모든 기본 스타일을 제거하고 처음부터 직접 지정합니다.

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

간단한 형태는 위와 같고, Eric Meyer 의 Reset CSS 처럼 모든 요소를 상세히 초기화하는 파일도 널리 쓰입니다.

### 노멀라이즈(normalize)

기본 스타일을 유지하되 브라우저 사이의 차이만 맞춥니다. `normalize.css` 라는 파일이 널리 쓰입니다. 제목의 크기 차이 같은 유용한 기본값은 남기므로 리셋보다 부드러운 방식입니다.

### 실무에서 많이 쓰는 최소 설정

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Noto Sans KR", "Malgun Gothic", sans-serif;
  line-height: 1.6;
  color: #222;
}

img {
  max-width: 100%;
  height: auto;
  display: block;
}

ul, ol {
  list-style: none;
  padding: 0;
  margin: 0;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  font: inherit;
  cursor: pointer;
}
```

`button { font: inherit; }` 을 지정하는 이유는 버튼이 브라우저 기본 글꼴을 사용해 주변 텍스트와 다르게 보이기 때문입니다.

## CSS 파일 작성 관례

### 파일 분리

프로젝트가 커지면 목적에 따라 파일을 나눕니다.

```
css/
├── reset.css       기본 스타일 초기화
├── common.css      전체에 공통으로 적용되는 스타일
├── layout.css      머리말, 바닥글, 전체 배치
├── components.css  버튼, 카드처럼 반복되는 부품
└── page-main.css   특정 페이지 전용
```

```html
<link rel="stylesheet" href="css/reset.css">
<link rel="stylesheet" href="css/common.css">
<link rel="stylesheet" href="css/layout.css">
<link rel="stylesheet" href="css/components.css">
```

연결 순서가 곧 적용 순서이므로, 일반적인 규칙을 먼저 두고 구체적인 규칙을 나중에 둡니다.

### 클래스 이름 짓기

이름은 **모양이 아니라 역할**을 나타내야 합니다.

```css
/* 권장하지 않는 방식: 나중에 색을 바꾸면 이름이 거짓말이 됩니다 */
.red-text { color: red; }
.big-font { font-size: 24px; }

/* 권장하는 방식 */
.error-message { color: red; }
.page-title { font-size: 24px; }
```

여러 단어를 이을 때는 하이픈으로 구분하는 표기를 널리 사용합니다. BEM 이라는 규칙에서는 블록, 요소, 상태를 다음과 같이 구분합니다.

```css
.card { }                /* 블록: 독립적인 부품 */
.card__title { }         /* 요소: 블록의 구성 요소 */
.card--featured { }      /* 수식어: 블록의 변형 */
```

```html
<div class="card card--featured">
  <h3 class="card__title">제목</h3>
</div>
```

## 개발자 도구로 CSS 확인하기

브라우저에서 F12 를 누르면 개발자 도구가 열립니다. Elements 탭에서 요소를 클릭하면 오른쪽에 적용된 CSS 가 표시됩니다.

확인할 수 있는 것은 다음과 같습니다.

- 어떤 규칙이 적용되었고 어떤 파일의 몇 번째 줄에서 왔는지 확인할 수 있습니다.
- 취소선이 그어진 선언은 다른 규칙에 덮여 적용되지 않은 것입니다.
- Computed 탭에서 최종 계산된 값을 볼 수 있습니다.
- 값을 그 자리에서 수정해 결과를 즉시 확인할 수 있습니다. 다만 새로 고치면 사라지므로 확정된 값은 파일에 옮겨 적어야 합니다.
- 체크박스를 해제해 특정 선언만 임시로 끌 수 있습니다.

CSS 가 적용되지 않을 때 개발자 도구를 여는 습관이 문제 해결 시간을 크게 줄여 줍니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CSS 적용 방법 비교</title>

  <!-- 외부 스타일 시트 -->
  <link rel="stylesheet" href="css/style.css">

  <!-- 내부 스타일 시트 -->
  <style>
    /* 전체 기본 설정 */
    *, *::before, *::after { box-sizing: border-box; }

    body {
      font-family: "Noto Sans KR", sans-serif;
      line-height: 1.6;
      margin: 0;
      padding: 24px;
      color: #222;
    }

    /* 여러 선택자에 공통 적용 */
    h1, h2 {
      color: #1a4f8a;
      margin-top: 0;
    }

    .box {
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 16px;
      background-color: #fafafa;
    }

    /* 단축 속성과 개별 속성의 순서에 주의합니다 */
    .highlight {
      background: #fff8e1;          /* 먼저 단축 속성 */
      background-color: #fff3c4;    /* 나중에 개별 속성으로 덮어씁니다 */
    }
  </style>
</head>
<body>
  <h1>CSS 적용 방법</h1>

  <div class="box">
    <h2>외부 스타일 시트</h2>
    <p>여러 페이지가 공유하는 스타일에 사용합니다.</p>
  </div>

  <div class="box highlight">
    <h2>내부 스타일 시트</h2>
    <p>이 문서에만 적용되는 스타일입니다.</p>
  </div>

  <div class="box">
    <h2>인라인 스타일</h2>
    <p style="color: #c62828; font-weight: bold;">
      이 문장만 빨간 굵은 글씨로 표시됩니다.
    </p>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **세미콜론을 빠뜨립니다.** 그 선언뿐 아니라 다음 선언까지 무시됩니다. CSS 는 오류를 알려 주지 않고 조용히 건너뛰므로 원인을 찾기 어렵습니다.
2. **`//` 로 주석을 씁니다.** CSS 에서는 `/* */` 만 유효합니다.
3. **선택자 사이의 쉼표를 빠뜨립니다.** `h1 h2` 는 자손 선택자가 되어 전혀 다른 대상을 가리킵니다.
4. **`<link>` 의 `rel="stylesheet"` 를 빠뜨립니다.** 파일 경로가 맞아도 스타일이 적용되지 않습니다.
5. **CSS 파일의 경로를 잘못 지정합니다.** 개발자 도구의 Network 탭에서 404 응답이 있는지 확인하시기 바랍니다.
6. **단축 속성 뒤에 개별 속성을 쓰는 순서를 반대로 합니다.** 단축 속성이 나중에 오면 앞서 지정한 개별 값이 초기화됩니다.
7. **값에 단위를 빠뜨립니다.** `width: 100` 은 무효입니다. `0` 은 예외적으로 단위 없이 쓸 수 있습니다.
8. **속성 이름의 철자를 틀립니다.** `background-colour` 처럼 잘못 쓴 선언은 조용히 무시됩니다.

## 연습 과제

1. 같은 문장에 인라인, 내부, 외부 세 가지 방식으로 각각 다른 색을 지정한 뒤 어떤 색이 적용되는지 확인하시기 바랍니다.
2. `<style>` 을 `<link>` 앞에 둔 경우와 뒤에 둔 경우의 결과를 비교하시기 바랍니다.
3. 세미콜론을 일부러 하나 빠뜨린 뒤, 어느 선언까지 적용되지 않는지 개발자 도구에서 확인하시기 바랍니다.
4. 위의 "실무에서 많이 쓰는 최소 설정" 을 `reset.css` 로 저장하고, 적용 전후의 페이지를 비교하시기 바랍니다.
5. 개발자 도구에서 임의의 웹사이트를 열어, 특정 글자에 적용된 CSS 규칙이 어느 파일 몇 번째 줄에서 왔는지 찾아보시기 바랍니다.

## 관련 페이지

- [01. HTML 기초와 문서 구조](01-HTML-Basics)
- [10. 선택자](10-CSS-Selectors)
- [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity)
