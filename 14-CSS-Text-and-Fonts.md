# 14. 텍스트와 폰트

이 페이지에서는 글꼴을 지정하는 방법, 글자와 문단의 모양을 조절하는 속성, 그리고 웹폰트를 적용하는 방법을 다룹니다.

## 글꼴 지정

### `font-family`

사용할 글꼴을 지정합니다. 쉼표로 여러 개를 나열하며, 브라우저는 앞에서부터 순서대로 확인해 사용자의 컴퓨터에 설치된 첫 번째 글꼴을 사용합니다. 이 목록을 폰트 스택(font stack)이라고 부릅니다.

```css
body {
  font-family: "Noto Sans KR", "Malgun Gothic", "맑은 고딕", sans-serif;
}
```

작성 규칙은 다음과 같습니다. 글꼴 이름에 공백이나 한글이 포함되면 큰따옴표로 감쌉니다. 목록의 마지막에는 반드시 일반 계열 이름을 넣습니다. 앞의 글꼴이 하나도 없을 때 사용할 최후의 대안이기 때문입니다.

### 일반 글꼴 계열

| 계열 | 특징 | 예 |
| --- | --- | --- |
| `serif` | 획의 끝에 장식이 있는 글꼴 | 바탕체, Times New Roman |
| `sans-serif` | 장식이 없는 글꼴 | 맑은 고딕, Arial |
| `monospace` | 모든 글자의 폭이 같은 글꼴 | Consolas, D2Coding |
| `cursive` | 필기체 | |
| `fantasy` | 장식적인 글꼴 | |
| `system-ui` | 운영체제의 기본 글꼴 | |

한글 웹사이트에서 널리 쓰이는 폰트 스택은 다음과 같습니다.

```css
body {
  font-family: "Pretendard", -apple-system, BlinkMacSystemFont,
               "Apple SD Gothic Neo", "Noto Sans KR", "Malgun Gothic",
               sans-serif;
}

code, pre {
  font-family: "D2Coding", Consolas, "Courier New", monospace;
}
```

`-apple-system` 과 `BlinkMacSystemFont` 는 운영체제의 기본 글꼴을 사용하라는 지시입니다. 별도 파일을 내려받지 않으므로 로딩이 빠릅니다.

### `font-size`

```css
font-size: 16px;
font-size: 1rem;
font-size: 1.25em;
font-size: 120%;
font-size: large;   /* 키워드: xx-small ~ xx-large */
```

글자 크기는 `rem` 으로 지정하는 편이 권장됩니다. 사용자가 브라우저 설정에서 기본 글꼴 크기를 바꾸면 함께 조정되기 때문입니다. 자세한 내용은 [12. 단위와 색상](12-CSS-Units-and-Colors) 을 참고하시기 바랍니다.

### `font-weight`

글자의 굵기입니다.

```css
font-weight: normal;   /* 400 과 같습니다 */
font-weight: bold;     /* 700 과 같습니다 */
font-weight: 300;      /* 100 부터 900 까지 100 단위로 지정합니다 */
font-weight: lighter;  /* 부모보다 한 단계 가늘게 */
font-weight: bolder;   /* 부모보다 한 단계 굵게 */
```

지정한 굵기가 글꼴에 포함되어 있지 않으면 브라우저가 가장 가까운 굵기를 사용하거나 인위적으로 굵게 만듭니다. 인위적으로 만든 굵은 글씨는 형태가 뭉개지므로, 웹폰트를 쓸 때는 필요한 굵기를 모두 불러와야 합니다.

### `font-style`

```css
font-style: normal;
font-style: italic;    /* 글꼴에 포함된 기울임체를 사용합니다 */
font-style: oblique;   /* 기존 글자를 기울입니다 */
```

한글 글꼴에는 기울임체가 없는 경우가 대부분이라 브라우저가 억지로 기울이며, 결과가 어색합니다. 한글 본문에는 사용을 자제하는 편이 좋습니다.

### `font` 단축 속성

```css
/* 순서: style weight size/line-height family */
font: italic bold 16px/1.5 "Noto Sans KR", sans-serif;
```

`font-size` 와 `font-family` 는 반드시 포함해야 하고, 생략한 나머지 속성은 초기값으로 되돌아갑니다. 실수하기 쉬우므로 개별 속성을 쓰는 편이 안전합니다.

## 글자 관련 속성

### `color`

글자 색을 지정합니다. 상속되는 속성이므로 부모에 지정하면 자식에게 전달됩니다.

```css
color: #333;
color: rgb(51 51 51);
color: currentColor;
```

### `line-height`

줄 사이의 간격입니다. 정확히는 한 줄이 차지하는 전체 높이입니다.

```css
line-height: 1.6;      /* 단위 없는 숫자: font-size 의 1.6배 */
line-height: 24px;
line-height: 150%;
line-height: normal;   /* 브라우저 기본값, 대략 1.2 정도입니다 */
```

**단위 없는 숫자로 지정하는 방식이 권장됩니다.** 이유는 상속 방식의 차이에 있습니다.

```css
/* 단위가 있는 경우: 계산된 값이 그대로 상속됩니다 */
.parent { font-size: 20px; line-height: 150%; }   /* 30px 이 자식에게 전달됩니다 */
.child  { font-size: 40px; }                       /* 40px 글자에 30px 줄 간격 → 겹칩니다 */

/* 단위가 없는 경우: 비율이 상속되어 각자 다시 계산됩니다 */
.parent { font-size: 20px; line-height: 1.5; }    /* 1.5 라는 비율이 전달됩니다 */
.child  { font-size: 40px; }                       /* 40 × 1.5 = 60px */
```

한글 본문에는 1.6 에서 1.8 사이가 읽기 편합니다. 제목처럼 큰 글자에는 1.2 에서 1.3 정도로 줄이는 편이 자연스럽습니다.

### `letter-spacing` 과 `word-spacing`

```css
letter-spacing: 0.5px;    /* 글자 사이 간격 */
letter-spacing: -0.02em;  /* 음수로 좁힐 수 있습니다 */
word-spacing: 2px;        /* 단어 사이 간격 */
```

한글은 단어 사이가 아니라 글자 단위로 배치되므로 `letter-spacing` 의 영향이 큽니다. 제목에 약간의 음수 값을 주면 밀도가 높아져 정돈된 느낌을 줍니다.

### `text-align`

```css
text-align: left;      /* 왼쪽 정렬 */
text-align: right;     /* 오른쪽 정렬 */
text-align: center;    /* 가운데 정렬 */
text-align: justify;   /* 양쪽 정렬 */
text-align: start;     /* 글의 진행 방향 기준 시작점 */
```

`justify` 는 줄의 양 끝을 맞추기 위해 단어 사이를 벌립니다. 한글에서는 글자 사이가 불규칙하게 벌어져 오히려 읽기 어려워지는 경우가 있습니다.

`text-align` 은 인라인 내용의 정렬을 지정합니다. 블록 요소 자체를 가운데로 옮기려면 `margin: 0 auto` 를 써야 합니다.

### `text-decoration`

```css
text-decoration: none;                          /* 링크의 밑줄을 제거합니다 */
text-decoration: underline;
text-decoration: line-through;
text-decoration: overline;

/* 개별 속성으로 세밀하게 지정합니다 */
text-decoration-line: underline;
text-decoration-color: #06c;
text-decoration-style: wavy;    /* solid, double, dotted, dashed, wavy */
text-decoration-thickness: 2px;
text-underline-offset: 4px;     /* 밑줄과 글자 사이의 간격 */

/* 단축 표기 */
text-decoration: underline wavy #c00 2px;
```

링크의 밑줄을 제거할 때는 대체 표시를 마련하는 편이 좋습니다. 색만으로 링크를 구분하면 색각 이상이 있는 사용자가 알아보기 어렵습니다.

```css
a {
  text-decoration: none;
  border-bottom: 1px solid currentColor;
}
```

### `text-transform`

```css
text-transform: uppercase;    /* 모두 대문자 */
text-transform: lowercase;    /* 모두 소문자 */
text-transform: capitalize;   /* 각 단어의 첫 글자만 대문자 */
text-transform: none;
```

화면 표시만 바뀌고 HTML 의 실제 글자는 그대로입니다. 복사하면 원래 글자가 복사됩니다.

### `text-indent`

첫 줄의 들여쓰기입니다.

```css
text-indent: 1em;      /* 한 글자만큼 들여씁니다 */
text-indent: -9999px;  /* 글자를 화면 밖으로 보냅니다 */
```

음수로 글자를 숨기는 방식은 예전에 이미지로 로고를 표시할 때 쓰였습니다. 현재는 `.sr-only` 방식을 쓰는 편이 권장됩니다. [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility) 을 참고하시기 바랍니다.

### `text-shadow`

```css
/* 가로 오프셋, 세로 오프셋, 흐림 반경, 색상 */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);

/* 쉼표로 여러 개를 겹칠 수 있습니다 */
text-shadow: 0 1px 0 #fff, 0 2px 4px rgba(0,0,0,0.2);

/* 테두리 효과 */
text-shadow: -1px -1px 0 #000, 1px -1px 0 #000,
             -1px 1px 0 #000, 1px 1px 0 #000;
```

### `vertical-align`

인라인 요소와 표 셀의 세로 정렬을 지정합니다.

```css
vertical-align: baseline;   /* 기본값 */
vertical-align: middle;
vertical-align: top;
vertical-align: bottom;
vertical-align: -3px;       /* 기준선에서의 상대 위치 */
```

블록 요소에는 적용되지 않습니다. 상자 안에서 내용을 세로 가운데에 놓으려면 Flexbox 의 `align-items: center` 를 쓰시기 바랍니다.

## 줄바꿈과 공백

### `white-space`

공백과 줄바꿈의 처리 방식을 지정합니다.

| 값 | 연속 공백 | 줄바꿈 문자 | 자동 줄바꿈 |
| --- | --- | --- | --- |
| `normal` | 합칩니다 | 무시합니다 | 합니다 |
| `nowrap` | 합칩니다 | 무시합니다 | 하지 않습니다 |
| `pre` | 유지합니다 | 유지합니다 | 하지 않습니다 |
| `pre-wrap` | 유지합니다 | 유지합니다 | 합니다 |
| `pre-line` | 합칩니다 | 유지합니다 | 합니다 |

```css
/* 한 줄로 유지합니다. 말줄임과 함께 자주 사용합니다 */
.nowrap { white-space: nowrap; }

/* 입력받은 줄바꿈을 그대로 보여 주면서 넘치면 자동 줄바꿈합니다 */
.user-text { white-space: pre-wrap; }
```

### `word-break` 와 `overflow-wrap`

긴 단어가 상자를 넘칠 때의 처리를 지정합니다.

```css
/* 단어 중간에서라도 잘라 줄을 바꿉니다 */
word-break: break-all;

/* 한중일 문자에 적합한 줄바꿈 규칙을 적용합니다 */
word-break: keep-all;

/* 넘칠 때만 단어를 자릅니다 */
overflow-wrap: break-word;
```

한글에는 `word-break: keep-all` 이 권장됩니다. 기본 설정에서는 한글이 글자 단위로 잘려 단어 중간에서 줄이 바뀌는데, `keep-all` 을 지정하면 어절 단위로 줄이 바뀌어 읽기 편해집니다.

긴 URL 이 상자를 넘치는 문제에는 `overflow-wrap: break-word` 가 적합합니다. 일반 단어는 그대로 두고 넘치는 경우에만 자르기 때문입니다.

```css
body {
  word-break: keep-all;
  overflow-wrap: break-word;
}
```

## 웹폰트

사용자의 컴퓨터에 없는 글꼴을 파일로 제공해 사용하는 방식입니다.

### `@font-face` 로 직접 등록

```css
@font-face {
  font-family: "Pretendard";
  src: url("/fonts/Pretendard-Regular.woff2") format("woff2"),
       url("/fonts/Pretendard-Regular.woff") format("woff");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Pretendard";
  src: url("/fonts/Pretendard-Bold.woff2") format("woff2");
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Pretendard", sans-serif;
}
```

같은 `font-family` 이름으로 굵기별 파일을 각각 등록하면, `font-weight: 700` 을 지정했을 때 브라우저가 알맞은 파일을 선택합니다.

### 폰트 형식

| 형식 | 설명 |
| --- | --- |
| `woff2` | 압축률이 가장 높습니다. 현재 표준입니다 |
| `woff` | 오래된 브라우저용 대안입니다 |
| `ttf`, `otf` | 용량이 커서 웹용으로는 적합하지 않습니다 |

현재 환경에서는 `woff2` 하나만 제공해도 대부분의 브라우저를 지원할 수 있습니다.

### `font-display`

웹폰트를 내려받는 동안 글자를 어떻게 표시할지 지정합니다.

| 값 | 동작 |
| --- | --- |
| `auto` | 브라우저 기본 동작을 따릅니다 |
| `block` | 최대 3초간 글자를 보이지 않게 합니다 |
| `swap` | 대체 글꼴로 먼저 표시하고 준비되면 교체합니다 |
| `fallback` | 짧게 숨긴 뒤 대체 글꼴로 표시합니다 |
| `optional` | 네트워크 상태에 따라 사용하지 않을 수도 있습니다 |

`swap` 이 가장 널리 쓰입니다. 글자가 보이지 않는 시간(FOIT, Flash of Invisible Text)을 없애 주기 때문입니다. 다만 글꼴이 교체되는 순간 글자 폭이 변하는 현상(FOUT, Flash of Unstyled Text)이 생깁니다.

### 구글 폰트 사용

```html
<head>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&display=swap" rel="stylesheet">
</head>
```

```css
body { font-family: "Noto Sans KR", sans-serif; }
```

`wght@400;700` 부분에서 필요한 굵기만 지정하시기 바랍니다. 한글 폰트는 글자 수가 많아 파일이 크므로, 사용하지 않는 굵기까지 불러오면 로딩이 눈에 띄게 느려집니다.

`preconnect` 는 폰트 서버와의 연결을 미리 준비해 로딩 시간을 줄이는 설정입니다.

### 한글 웹폰트의 용량 문제

영문 폰트는 글자가 수백 개지만 한글은 조합 가능한 글자가 11,172자입니다. 그만큼 파일이 큽니다. 대응 방법은 다음과 같습니다.

**서브셋(subset)**: 실제로 사용하는 글자만 남긴 폰트 파일을 만듭니다. 자주 쓰이는 2,350자만 포함하면 용량이 크게 줄어듭니다.

**유니코드 범위 지정**: 필요한 문자 범위만 불러옵니다.

```css
@font-face {
  font-family: "MyFont";
  src: url("myfont-korean.woff2") format("woff2");
  unicode-range: U+AC00-D7A3;   /* 한글 음절 영역 */
}
```

**가변 폰트(variable font)**: 하나의 파일에 여러 굵기가 들어 있어 굵기별 파일을 따로 내려받지 않아도 됩니다.

```css
@font-face {
  font-family: "Pretendard Variable";
  src: url("PretendardVariable.woff2") format("woff2-variations");
  font-weight: 45 920;   /* 지원하는 굵기 범위 */
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>텍스트와 폰트</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --text: #1f2937;
      --muted: #6b7280;
      --brand: #1a4f8a;
    }

    * { box-sizing: border-box; }

    body {
      font-family: "Noto Sans KR", "Malgun Gothic", sans-serif;
      font-size: 1rem;
      line-height: 1.75;
      color: var(--text);
      word-break: keep-all;        /* 한글을 어절 단위로 줄바꿈합니다 */
      overflow-wrap: break-word;   /* 긴 URL 은 잘라서 넘치지 않게 합니다 */
      margin: 0;
      padding: 40px 20px;
    }

    article {
      max-width: 65ch;   /* 읽기 좋은 줄 길이 */
      margin-inline: auto;
    }

    h1 {
      font-size: clamp(1.75rem, 1.2rem + 2vw, 2.5rem);
      font-weight: 700;
      line-height: 1.25;
      letter-spacing: -0.02em;
      color: var(--brand);
      margin-bottom: 8px;
    }

    .meta {
      font-size: 0.875rem;
      color: var(--muted);
      margin-top: 0;
    }

    h2 {
      font-size: 1.375rem;
      line-height: 1.4;
      margin-top: 40px;
      padding-bottom: 8px;
      border-bottom: 2px solid var(--brand);
    }

    /* 첫 문단 강조 */
    article > p:first-of-type {
      font-size: 1.125rem;
      color: #374151;
    }

    /* 링크: 밑줄 대신 아래 테두리로 간격을 조절합니다 */
    a {
      color: var(--brand);
      text-decoration: underline;
      text-underline-offset: 4px;
      text-decoration-thickness: 1px;
    }
    a:hover { text-decoration-thickness: 2px; }

    /* 코드 */
    code {
      font-family: "D2Coding", Consolas, monospace;
      font-size: 0.9em;
      background: #f3f4f6;
      padding: 2px 5px;
      border-radius: 4px;
    }

    /* 인용 */
    blockquote {
      margin: 24px 0;
      padding: 12px 20px;
      border-left: 4px solid var(--brand);
      background: #f8fafc;
      font-style: normal;
      color: #374151;
    }

    /* 사용자 입력을 원문 그대로 표시합니다 */
    .user-input {
      white-space: pre-wrap;
      background: #fffbeb;
      padding: 12px;
      border-radius: 6px;
    }

    /* 한 줄 말줄임 */
    .title-ellipsis {
      max-width: 320px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      border: 1px dashed #d1d5db;
      padding: 6px 10px;
    }

    ::selection { background: var(--brand); color: #fff; }
  </style>
</head>
<body>
  <article>
    <h1>웹 타이포그래피의 기본</h1>
    <p class="meta">2026년 9월 14일 · 홍길동</p>

    <p>
      읽기 좋은 본문을 만드는 일은 글꼴을 고르는 일보다 줄 간격과 줄 길이를 정하는 일에
      더 크게 좌우됩니다. 이 문서에서는 그 기준을 정리합니다.
    </p>

    <h2>줄 간격</h2>
    <p>
      한글 본문에는 <code>line-height: 1.6</code> 에서 <code>1.8</code> 사이가 적당합니다.
      단위 없는 숫자로 지정해야 자식 요소에서 글자 크기가 달라져도 비율이 유지됩니다.
      자세한 내용은 <a href="#">줄 간격 설명</a>을 참고하시기 바랍니다.
    </p>

    <blockquote>
      한 줄에 45자에서 75자 사이일 때 가장 읽기 편하다고 알려져 있습니다.
    </blockquote>

    <h2>줄바꿈 규칙</h2>
    <p>
      기본 설정에서는 한글이 글자 단위로 잘려 단어 중간에서 줄이 바뀝니다.
      <code>word-break: keep-all</code> 을 지정하면 어절 단위로 줄이 바뀝니다.
    </p>

    <h2>사용자 입력 표시</h2>
    <div class="user-input">첫째 줄
      둘째 줄에는     공백이 여러 개 있습니다
    셋째 줄</div>

    <h2>말줄임</h2>
    <p class="title-ellipsis">이 제목은 상자보다 길어서 끝부분이 말줄임표로 표시됩니다</p>
  </article>
</body>
</html>
```

## 자주 하는 실수

1. **폰트 스택 마지막에 일반 계열을 넣지 않습니다.** 지정한 글꼴이 모두 없으면 브라우저 기본 글꼴이 그대로 쓰입니다.
2. **`line-height` 에 단위를 붙입니다.** 자식 요소의 글자 크기가 다를 때 줄 간격이 어긋납니다.
3. **한글 본문에 `word-break: keep-all` 을 지정하지 않습니다.** 단어 중간에서 줄이 바뀌어 읽기 불편해집니다.
4. **`word-break: break-all` 을 본문 전체에 지정합니다.** 모든 단어가 아무 데서나 잘립니다. 넘침 대응에는 `overflow-wrap: break-word` 가 적합합니다.
5. **웹폰트의 굵기를 모두 불러옵니다.** 한글 폰트는 파일이 크므로 필요한 굵기만 지정해야 합니다.
6. **`font-display` 를 지정하지 않습니다.** 폰트를 내려받는 동안 글자가 보이지 않는 시간이 생깁니다.
7. **`text-align: center` 로 블록 요소를 가운데 옮기려 합니다.** 이 속성은 안쪽의 인라인 내용만 정렬합니다.
8. **링크의 밑줄만 제거하고 다른 구분 표시를 두지 않습니다.** 색으로만 구분되면 알아보기 어렵습니다.

## 연습 과제

1. `line-height` 를 단위 있는 값과 없는 값으로 각각 지정하고, 글자 크기가 다른 자식 요소에서 어떤 차이가 생기는지 확인하시기 바랍니다.
2. 긴 한글 문단에 `word-break: keep-all` 을 켜고 끄면서 줄바꿈 위치를 비교하시기 바랍니다.
3. 구글 폰트에서 한글 글꼴 하나를 연결하고, 개발자 도구의 Network 탭에서 파일 크기를 확인하시기 바랍니다. 굵기를 하나만 지정했을 때와 네 개를 지정했을 때를 비교합니다.
4. `white-space` 의 다섯 가지 값을 같은 문단에 각각 적용해 결과를 비교하시기 바랍니다.
5. 본문 너비를 `65ch` 로 제한한 글과 제한하지 않은 글을 나란히 두고 읽기 편한 정도를 비교하시기 바랍니다.
6. `text-shadow` 를 네 방향으로 겹쳐 글자에 테두리를 만드시기 바랍니다.

## 관련 페이지

- [02. 텍스트 관련 태그](02-HTML-Text-Tags)
- [12. 단위와 색상](12-CSS-Units-and-Colors)
- [13. 박스 모델](13-CSS-Box-Model)
