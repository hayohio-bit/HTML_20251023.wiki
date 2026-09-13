# 03. 목록과 표

이 페이지에서는 항목을 나열하는 목록 태그와 행과 열로 데이터를 정리하는 표 태그를 다룹니다. 두 종류 모두 구조가 정해져 있어서 태그를 조합하는 순서를 외워 두어야 합니다.

## 목록

목록은 세 종류가 있습니다. 순서가 없는 목록, 순서가 있는 목록, 그리고 용어와 설명을 짝지어 나열하는 목록입니다.

### `<ul>` 순서 없는 목록

unordered list 의 약자입니다. 항목 사이에 순서 관계가 없을 때 사용합니다. 각 항목은 `<li>`(list item)로 감쌉니다. 브라우저는 항목 앞에 점 기호를 표시합니다.

```html
<ul>
  <li>사과</li>
  <li>바나나</li>
  <li>딸기</li>
</ul>
```

### `<ol>` 순서 있는 목록

ordered list 의 약자입니다. 조리법의 단계나 순위처럼 순서에 의미가 있을 때 사용합니다. 브라우저가 번호를 자동으로 매깁니다.

```html
<ol>
  <li>재료를 준비합니다.</li>
  <li>물을 끓입니다.</li>
  <li>면을 넣습니다.</li>
</ol>
```

ol 의 속성은 다음과 같습니다.

| 속성 | 값 | 설명 |
| --- | --- | --- |
| `type` | `1`, `a`, `A`, `i`, `I` | 번호의 표기 방식 |
| `start` | 정수 | 시작 번호 |
| `reversed` | (불리언) | 번호를 역순으로 매김 |

```html
<!-- 5번부터 시작하는 목록 -->
<ol start="5">
  <li>다섯 번째 단계</li>
  <li>여섯 번째 단계</li>
</ol>

<!-- 로마 숫자 소문자로 표기 -->
<ol type="i">
  <li>서론</li>
  <li>본론</li>
</ol>

<!-- 역순 -->
<ol reversed>
  <li>3위 후보</li>
  <li>2위 후보</li>
  <li>1위 후보</li>
</ol>
```

`type` 속성은 표시 방식을 지정하므로 CSS 의 `list-style-type` 으로 대신하는 편이 권장됩니다. 다만 `start` 와 `reversed` 는 번호 값 자체를 바꾸는 기능이므로 HTML 속성으로 지정해야 합니다.

### 목록 중첩

목록 안에 목록을 넣을 수 있습니다. 중첩할 때는 안쪽 목록을 `<li>` **안에** 넣어야 합니다. `<li>` 와 `<li>` 사이에 두면 잘못된 구조가 됩니다.

```html
<!-- 올바른 중첩 -->
<ul>
  <li>과일
    <ul>
      <li>사과</li>
      <li>배</li>
    </ul>
  </li>
  <li>채소</li>
</ul>

<!-- 잘못된 중첩: ul 이 li 밖에 있습니다 -->
<ul>
  <li>과일</li>
  <ul>
    <li>사과</li>
  </ul>
</ul>
```

ul 과 ol 을 섞어서 중첩할 수도 있습니다.

```html
<ol>
  <li>준비 단계
    <ul>
      <li>재료 구입</li>
      <li>도구 확인</li>
    </ul>
  </li>
  <li>조리 단계</li>
</ol>
```

### `<dl>` 설명 목록

description list 의 약자입니다. 용어와 그 설명을 짝지어 나열합니다. `<dt>`(description term)에 용어를, `<dd>`(description description)에 설명을 넣습니다.

```html
<dl>
  <dt>HTML</dt>
  <dd>웹 페이지의 구조를 기술하는 마크업 언어입니다.</dd>

  <dt>CSS</dt>
  <dd>웹 페이지의 시각적 표현을 지정하는 스타일 언어입니다.</dd>
</dl>
```

하나의 용어에 여러 설명을 붙이거나, 여러 용어에 하나의 설명을 붙일 수도 있습니다.

```html
<dl>
  <dt>Flexbox</dt>
  <dt>Grid</dt>
  <dd>CSS 의 대표적인 레이아웃 방식입니다.</dd>

  <dt>margin</dt>
  <dd>요소 바깥쪽 여백입니다.</dd>
  <dd>인접한 margin 은 서로 상쇄될 수 있습니다.</dd>
</dl>
```

용어와 설명을 하나의 묶음으로 감싸야 CSS 를 적용하기 쉬운 경우가 많습니다. HTML5.2 부터 `<div>` 로 각 쌍을 감싸는 방식이 허용됩니다.

```html
<dl>
  <div>
    <dt>배송비</dt>
    <dd>3,000원</dd>
  </div>
  <div>
    <dt>배송 기간</dt>
    <dd>2~3일</dd>
  </div>
</dl>
```

### 목록의 CSS 표시 제어

```css
/* 점 기호를 없앱니다. 메뉴를 만들 때 자주 사용합니다 */
ul {
  list-style: none;
  padding-left: 0;   /* 브라우저 기본 들여쓰기도 함께 제거합니다 */
  margin: 0;
}

/* 기호 종류를 바꿉니다 */
ul { list-style-type: square; }   /* disc, circle, square, none */
ol { list-style-type: decimal-leading-zero; }  /* 01, 02, 03 */

/* 기호를 이미지로 바꿉니다 */
ul { list-style-image: url("check.png"); }

/* 기호를 목록 상자 안쪽에 배치합니다 */
ul { list-style-position: inside; }  /* 기본값은 outside */
```

목록으로 가로 메뉴를 만드는 방식은 실무에서 매우 자주 쓰입니다.

```html
<nav>
  <ul class="menu">
    <li><a href="#">홈</a></li>
    <li><a href="#">소개</a></li>
    <li><a href="#">문의</a></li>
  </ul>
</nav>
```

```css
.menu {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 20px;
}
```

## 표

표는 행과 열로 이루어진 데이터를 나타냅니다. 데이터의 관계를 보여 주는 용도이며, 화면을 나누는 레이아웃 용도로 사용하면 안 됩니다. 레이아웃은 [19. Flexbox](19-CSS-Flexbox) 와 [20. Grid](20-CSS-Grid) 로 구현해야 합니다.

### 기본 구조

```html
<table>
  <tr>
    <td>1행 1열</td>
    <td>1행 2열</td>
  </tr>
  <tr>
    <td>2행 1열</td>
    <td>2행 2열</td>
  </tr>
</table>
```

- `<table>` 은 표 전체를 감쌉니다.
- `<tr>`(table row)은 한 행을 나타냅니다.
- `<td>`(table data)는 한 칸, 즉 셀을 나타냅니다.

행을 먼저 만들고 그 안에 셀을 넣는 순서입니다. 열을 기준으로 작성하는 구조가 아니라는 점을 기억하시기 바랍니다.

### `<th>` 제목 셀

table header 의 약자입니다. 그 행이나 열이 무엇을 나타내는지 알려 주는 셀입니다. 브라우저는 굵은 글씨에 가운데 정렬로 표시합니다.

```html
<table>
  <tr>
    <th>이름</th>
    <th>학과</th>
    <th>학년</th>
  </tr>
  <tr>
    <td>김철수</td>
    <td>컴퓨터공학</td>
    <td>2</td>
  </tr>
</table>
```

`th` 에는 `scope` 속성을 붙이는 편이 좋습니다. 이 제목 셀이 열을 설명하는지 행을 설명하는지 알려 주는 속성이며, 스크린 리더가 셀을 읽을 때 어떤 제목과 연결할지 판단하는 근거가 됩니다.

```html
<tr>
  <th scope="col">이름</th>
  <th scope="col">학과</th>
</tr>
<tr>
  <th scope="row">1반</th>
  <td>30명</td>
</tr>
```

| `scope` 값 | 의미 |
| --- | --- |
| `col` | 이 셀은 해당 열 전체의 제목입니다 |
| `row` | 이 셀은 해당 행 전체의 제목입니다 |
| `colgroup` | 여러 열로 이루어진 그룹의 제목입니다 |
| `rowgroup` | 여러 행으로 이루어진 그룹의 제목입니다 |

### `<caption>` 표의 제목

표 전체의 제목입니다. `<table>` 을 연 직후, 다른 어떤 요소보다 먼저 와야 합니다.

```html
<table>
  <caption>2026년 1분기 판매 실적</caption>
  <tr>
    <th scope="col">월</th>
    <th scope="col">매출</th>
  </tr>
  <tr>
    <td>1월</td>
    <td>1,200만원</td>
  </tr>
</table>
```

caption 을 쓰면 스크린 리더 사용자가 표에 진입하기 전에 무슨 표인지 알 수 있습니다. 화면에 표시하고 싶지 않다면 CSS 로 숨기되, `display: none` 대신 보조 기술에는 읽히는 방식을 써야 합니다. 자세한 방법은 [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility) 을 참고하시기 바랍니다.

### `<thead>`, `<tbody>`, `<tfoot>` 행 그룹

표의 머리글 영역, 본문 영역, 바닥글 영역을 구분합니다.

```html
<table>
  <caption>월별 매출</caption>
  <thead>
    <tr>
      <th scope="col">월</th>
      <th scope="col">매출</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1월</td>
      <td>1,200</td>
    </tr>
    <tr>
      <td>2월</td>
      <td>1,450</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">합계</th>
      <td>2,650</td>
    </tr>
  </tfoot>
</table>
```

세 요소를 나누면 다음과 같은 이점이 있습니다. 표가 길 때 `thead` 영역만 고정하는 CSS 를 적용하기 쉽습니다. 인쇄할 때 여러 장에 걸쳐 머리글이 반복 출력됩니다. 영역별로 다른 스타일을 지정하기 쉽습니다.

작성 순서는 `thead`, `tbody`, `tfoot` 순입니다. 과거 규격에서는 `tfoot` 을 `tbody` 앞에 써야 했지만 HTML5 에서는 마지막에 씁니다.

`tbody` 를 명시하지 않아도 브라우저가 자동으로 삽입합니다. 개발자 도구에서 작성하지 않은 `tbody` 가 보이는 이유가 여기에 있습니다.

### 셀 병합

`colspan` 은 가로 방향으로, `rowspan` 은 세로 방향으로 셀을 합칩니다. 값에는 합칠 셀의 개수를 적습니다.

```html
<table border="1">
  <tr>
    <th colspan="3">1학기 시간표</th>
  </tr>
  <tr>
    <th>교시</th>
    <th>월요일</th>
    <th>화요일</th>
  </tr>
  <tr>
    <td>1교시</td>
    <td rowspan="2">HTML 실습</td>
    <td>CSS 이론</td>
  </tr>
  <tr>
    <td>2교시</td>
    <td>CSS 실습</td>
  </tr>
</table>
```

병합할 때 주의할 점은 다음과 같습니다. `rowspan="2"` 로 위쪽 셀을 아래로 늘렸다면, 아래 행에서는 그 자리의 `<td>` 를 **쓰지 않아야** 합니다. 위 예시의 마지막 행에 `<td>` 가 두 개만 있는 이유가 여기에 있습니다. 이 규칙을 놓치면 칸이 하나씩 밀려 표가 어긋납니다.

각 행의 실제 칸 수를 세어 보는 방법으로 검증할 수 있습니다. 위 예시에서 모든 행은 3칸입니다. 1행은 `colspan="3"` 인 셀 하나로 3칸, 3행은 `1교시` + `HTML 실습` + `CSS 이론` 으로 3칸, 4행은 `2교시` + (위에서 내려온 병합 셀) + `CSS 실습` 로 3칸입니다.

### `<col>` 과 `<colgroup>` 열 단위 지정

행이 아니라 열 단위로 스타일을 지정할 때 사용합니다. `<table>` 안에서 `caption` 다음, 첫 번째 행보다 앞에 위치해야 합니다.

```html
<table>
  <colgroup>
    <col style="background-color: #f5f5f5;">
    <col span="2" style="width: 120px;">
  </colgroup>
  <tr>
    <th>항목</th>
    <th>2025년</th>
    <th>2026년</th>
  </tr>
  <tr>
    <td>매출</td>
    <td>100</td>
    <td>140</td>
  </tr>
</table>
```

`span` 속성은 하나의 `<col>` 이 몇 개의 열에 적용될지를 지정합니다. `col` 로 지정할 수 있는 CSS 속성은 제한적이며 `width`, `background`, `border`, `visibility` 정도만 동작합니다.

### 표의 CSS 기본 설정

브라우저 기본 상태에서는 셀마다 테두리가 따로 그려져 이중선처럼 보입니다. `border-collapse` 로 테두리를 하나로 합칩니다.

```css
table {
  border-collapse: collapse;  /* separate 가 기본값입니다 */
  width: 100%;
}

th, td {
  border: 1px solid #ddd;
  padding: 8px 12px;
  text-align: left;
}

thead th {
  background-color: #f2f2f2;
}

/* 짝수 행에 배경색을 넣어 읽기 쉽게 만듭니다 */
tbody tr:nth-child(even) {
  background-color: #fafafa;
}
```

`border-collapse: separate` 상태에서는 `border-spacing` 으로 셀 사이 간격을 조절할 수 있습니다.

```css
table {
  border-collapse: separate;
  border-spacing: 4px 8px;   /* 가로 간격, 세로 간격 */
}
```

`table-layout` 은 열 너비를 계산하는 방식을 정합니다.

| 값 | 동작 |
| --- | --- |
| `auto` | 내용의 길이에 따라 열 너비를 자동으로 조정합니다. 기본값입니다 |
| `fixed` | 첫 번째 행과 `col` 의 지정값으로 너비를 확정합니다. 표가 클수록 렌더링이 빠릅니다 |

### 반응형 표

표는 열이 많으면 좁은 화면에서 넘칩니다. 가장 간단한 대응은 가로 스크롤을 허용하는 방법입니다.

```html
<div class="table-wrap">
  <table>...</table>
</div>
```

```css
.table-wrap {
  overflow-x: auto;
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>목록과 표 예시</title>
  <style>
    body { font-family: sans-serif; padding: 20px; }
    table { border-collapse: collapse; margin-top: 16px; }
    caption { text-align: left; font-weight: bold; margin-bottom: 8px; }
    th, td { border: 1px solid #ccc; padding: 8px 12px; }
    thead th { background: #eee; }
    .menu { list-style: none; padding: 0; display: flex; gap: 16px; }
  </style>
</head>
<body>
  <nav>
    <ul class="menu">
      <li><a href="#course">교육 과정</a></li>
      <li><a href="#fee">수강료</a></li>
    </ul>
  </nav>

  <h2 id="course">교육 과정</h2>
  <ol>
    <li>HTML 기초
      <ul>
        <li>문서 구조</li>
        <li>텍스트 태그</li>
      </ul>
    </li>
    <li>CSS 기초
      <ul>
        <li>선택자</li>
        <li>박스 모델</li>
      </ul>
    </li>
  </ol>

  <h2 id="fee">수강료</h2>
  <table>
    <caption>과정별 수강료 안내</caption>
    <colgroup>
      <col style="width: 180px;">
      <col span="2">
    </colgroup>
    <thead>
      <tr>
        <th scope="col">과정</th>
        <th scope="col">기간</th>
        <th scope="col">수강료</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">HTML 기초</th>
        <td>4주</td>
        <td>200,000원</td>
      </tr>
      <tr>
        <th scope="row">CSS 심화</th>
        <td>6주</td>
        <td>300,000원</td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <th scope="row" colspan="2">합계</th>
        <td>500,000원</td>
      </tr>
    </tfoot>
  </table>

  <h2>용어 정리</h2>
  <dl>
    <dt>시맨틱 태그</dt>
    <dd>내용의 의미를 나타내는 태그입니다.</dd>
    <dt>박스 모델</dt>
    <dd>요소의 크기를 content, padding, border, margin 으로 계산하는 방식입니다.</dd>
  </dl>
</body>
</html>
```

## 자주 하는 실수

1. **`<ul>` 을 `<li>` 사이에 넣습니다.** 중첩 목록은 반드시 부모 `<li>` 안에 넣어야 합니다.
2. **`<ul>` 의 직계 자식으로 `<li>` 가 아닌 요소를 넣습니다.** `<ul>` 바로 아래에는 `<li>` 만 올 수 있습니다. 다른 요소는 `<li>` 안에 넣으시기 바랍니다.
3. **표로 화면 레이아웃을 짭니다.** 스크린 리더가 표로 인식해 행과 열을 읽으며, 반응형 대응도 어렵습니다.
4. **`rowspan` 을 쓴 다음 행에서 셀을 지우지 않습니다.** 칸 수가 맞지 않아 표가 어긋나는 가장 흔한 원인입니다.
5. **`border-collapse: collapse` 를 지정하지 않아 테두리가 이중으로 보입니다.**
6. **`th` 없이 모든 셀을 `td` 로만 만듭니다.** 제목 셀이 없으면 보조 기술이 각 데이터가 무엇인지 안내할 수 없습니다.
7. **`list-style: none` 만 지정하고 `padding-left: 0` 을 빠뜨립니다.** 기호는 사라졌는데 왼쪽 여백이 남아 정렬이 어긋납니다.

## 연습 과제

1. 좋아하는 음식 다섯 가지를 `ul` 로 나열하고, 각 항목 아래에 재료를 중첩 목록으로 넣으시기 바랍니다.
2. 본인의 일주일 시간표를 `table` 로 만드시기 바랍니다. `caption`, `thead`, `tbody`, `scope` 를 모두 사용하고, 연강 과목은 `rowspan` 으로 병합합니다.
3. 위 2번 표에 `border-collapse: collapse` 와 짝수 행 배경색을 적용하시기 바랍니다.
4. `dl` 을 사용해 지금까지 배운 HTML 용어 다섯 개의 뜻을 정리하시기 바랍니다.

## 관련 페이지

- [02. 텍스트 관련 태그](02-HTML-Text-Tags)
- [05. 폼(입력 양식)](05-HTML-Forms)
- [10. 선택자](10-CSS-Selectors)
