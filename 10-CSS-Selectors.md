# 10. 선택자

선택자(selector)는 스타일을 적용할 대상을 고르는 표현식입니다. CSS 를 잘 쓴다는 말은 선택자를 정확하게 쓴다는 말과 거의 같습니다. 이 페이지에서는 선택자의 모든 종류를 다룹니다.

## 기본 선택자

### 전체 선택자

`*` 는 모든 요소를 선택합니다.

```css
* {
  margin: 0;
  padding: 0;
}
```

모든 요소를 검사하므로 남용하면 성능에 영향을 줄 수 있습니다. 초기화 용도로 문서 맨 위에서 한 번 쓰는 정도가 적당합니다.

### 태그 선택자

태그 이름으로 선택합니다. 요소 선택자 또는 타입 선택자라고도 부릅니다.

```css
p { line-height: 1.6; }
h1 { font-size: 32px; }
```

### 클래스 선택자

`class` 속성 값 앞에 마침표를 붙입니다. 가장 많이 쓰이는 선택자입니다.

```css
.btn { padding: 10px 20px; }
```

```html
<button class="btn">버튼</button>
<a href="#" class="btn">링크형 버튼</a>
```

### id 선택자

`id` 속성 값 앞에 우물 정 기호를 붙입니다.

```css
#header { background: #333; }
```

`id` 는 문서에 하나만 존재하므로 재사용할 수 없고, 명시도가 매우 높아 나중에 덮어쓰기 어렵습니다. 스타일 지정에는 클래스를 쓰는 편이 권장됩니다.

### 선택자 결합

여러 조건을 동시에 만족하는 요소를 고를 때는 공백 없이 붙여 씁니다.

```css
/* p 태그이면서 notice 클래스를 가진 요소 */
p.notice { color: #c00; }

/* btn 과 primary 를 모두 가진 요소 */
.btn.primary { background: #06c; }

/* id 가 main 이면서 active 클래스를 가진 요소 */
#main.active { display: block; }
```

`.btn.primary` 와 `.btn .primary` 는 완전히 다릅니다. 공백이 없으면 하나의 요소가 두 클래스를 모두 가진 경우를 뜻하고, 공백이 있으면 `.btn` 안에 있는 `.primary` 를 뜻합니다. 이 차이가 초보자가 가장 자주 겪는 혼동입니다.

### 그룹 선택자

쉼표로 구분해 여러 대상에 같은 스타일을 적용합니다.

```css
h1, h2, h3, .title {
  font-weight: bold;
  color: #222;
}
```

## 결합자

요소 사이의 관계를 이용해 선택합니다. 네 종류가 있습니다.

```html
<div class="wrap">
  <p>1. wrap 의 자식이자 자손</p>
  <section>
    <p>2. wrap 의 자손이지만 자식은 아님</p>
  </section>
  <h2>기준 요소</h2>
  <p>3. h2 의 바로 다음 형제</p>
  <p>4. h2 의 형제</p>
  <span>5. h2 의 형제</span>
</div>
```

### 자손 결합자 (공백)

`A B` 는 A 의 안쪽 어느 깊이에 있든 모든 B 를 선택합니다.

```css
.wrap p { color: red; }
```

위 예시에서 1번과 2번 문단이 모두 선택됩니다.

### 자식 결합자 (`>`)

`A > B` 는 A 의 **직계 자식**인 B 만 선택합니다. 손자 이하는 선택하지 않습니다.

```css
.wrap > p { color: blue; }
```

위 예시에서 1번, 3번, 4번 문단이 선택됩니다. `<section>` 안에 있는 2번 문단은 손자이므로 선택되지 않습니다.

### 일반 형제 결합자 (`~`)

`A ~ B` 는 A 와 같은 부모를 가지면서 A **뒤에 오는** 모든 B 를 선택합니다.

```css
h2 ~ p { color: green; }
```

위 예시에서 3번과 4번 문단이 선택됩니다. 1번 문단은 h2 보다 앞에 있으므로 선택되지 않습니다. CSS 에는 "앞의 형제" 를 선택하는 결합자가 없습니다.

### 인접 형제 결합자 (`+`)

`A + B` 는 A 의 **바로 다음** 형제인 B 하나만 선택합니다.

```css
h2 + p { font-weight: bold; }
```

위 예시에서 3번 문단만 선택됩니다.

`+` 는 제목 바로 다음 문단의 여백을 조정하거나, 연속된 항목 사이에만 구분선을 넣을 때 유용합니다.

```css
/* 항목 사이에만 선을 넣습니다. 첫 항목 위에는 선이 없습니다 */
.item + .item {
  border-top: 1px solid #eee;
}
```

## 속성 선택자

속성의 존재 여부나 값으로 선택합니다.

```css
/* target 속성이 있는 모든 요소 */
[target] { color: #06c; }

/* type 속성 값이 정확히 text 인 요소 */
input[type="text"] { border: 1px solid #999; }

/* class 값에 btn 이라는 단어가 공백으로 구분되어 포함된 요소 */
[class~="btn"] { cursor: pointer; }

/* lang 값이 en 이거나 en- 으로 시작하는 요소 */
[lang|="en"] { font-style: italic; }

/* href 가 https 로 시작하는 요소 */
a[href^="https"] { color: green; }

/* href 가 .pdf 로 끝나는 요소 */
a[href$=".pdf"]::after { content: " (PDF)"; }

/* href 안에 example 이 포함된 요소 */
a[href*="example"] { text-decoration: underline; }

/* 대소문자를 구분하지 않고 비교합니다 */
a[href$=".PDF" i] { color: red; }
```

| 표기 | 의미 |
| --- | --- |
| `[attr]` | 속성이 존재함 |
| `[attr="값"]` | 값이 정확히 일치함 |
| `[attr~="값"]` | 공백으로 구분된 목록에 그 값이 있음 |
| `[attr\|="값"]` | 값과 같거나 `값-` 으로 시작함 |
| `[attr^="값"]` | 값으로 시작함 |
| `[attr$="값"]` | 값으로 끝남 |
| `[attr*="값"]` | 값을 포함함 |
| `[attr="값" i]` | 대소문자를 구분하지 않음 |

속성 선택자는 폼 요소를 다룰 때 특히 유용합니다.

```css
input[type="text"],
input[type="email"],
input[type="password"] {
  width: 100%;
  padding: 8px;
}

input[required] { border-left: 3px solid #f60; }
input[disabled] { background: #eee; cursor: not-allowed; }
```

## 의사 클래스

의사 클래스(pseudo-class)는 요소의 특정 **상태**를 선택합니다. 콜론 하나로 시작합니다.

### 사용자 동작 상태

```css
a:link     { color: #06c; }   /* 방문하지 않은 링크 */
a:visited  { color: #639; }   /* 방문한 링크 */
a:hover    { color: #049; }   /* 마우스를 올린 상태 */
a:active   { color: #f60; }   /* 누르고 있는 순간 */
a:focus    { outline: 2px solid #06c; }  /* 포커스를 받은 상태 */
```

링크에 네 가지를 모두 지정할 때는 link, visited, hover, active 순서로 써야 합니다. 순서가 바뀌면 나중에 선언된 규칙이 앞선 규칙을 덮어써서 일부 상태가 표시되지 않습니다.

`:focus-visible` 은 키보드로 이동해 왔을 때만 적용됩니다. 마우스 클릭 시에는 테두리를 보이지 않으면서 키보드 사용자에게는 위치를 알려 줄 수 있습니다.

```css
button:focus-visible { outline: 3px solid #06c; outline-offset: 2px; }
```

`:focus-within` 은 자신 또는 자손 가운데 하나라도 포커스를 받으면 적용됩니다.

```css
/* 입력란에 커서가 놓이면 감싸는 상자의 테두리가 바뀝니다 */
.field:focus-within { border-color: #06c; }
```

### 구조 관련 의사 클래스

```html
<ul>
  <li>첫 번째</li>
  <li>두 번째</li>
  <li>세 번째</li>
  <li>네 번째</li>
  <li>다섯 번째</li>
</ul>
```

```css
li:first-child  { font-weight: bold; }    /* 첫 번째 */
li:last-child   { border-bottom: none; }  /* 마지막 */
li:nth-child(3) { color: red; }           /* 세 번째 */
li:nth-child(odd)  { background: #f5f5f5; }  /* 홀수 번째 */
li:nth-child(even) { background: #fff; }     /* 짝수 번째 */
li:nth-last-child(2) { color: blue; }     /* 뒤에서 두 번째 */
li:only-child { list-style: none; }       /* 형제가 없는 유일한 자식 */
```

`nth-child` 의 괄호 안에는 `an+b` 형태의 수식을 쓸 수 있습니다. `n` 은 0부터 시작하는 정수입니다.

| 표기 | 선택되는 항목 |
| --- | --- |
| `2n` 또는 `even` | 2, 4, 6, ... |
| `2n+1` 또는 `odd` | 1, 3, 5, ... |
| `3n` | 3, 6, 9, ... |
| `n+4` | 4번째부터 끝까지 |
| `-n+3` | 처음 3개 |
| `3n+1` | 1, 4, 7, ... |

```css
/* 4번째 항목부터 숨깁니다 */
li:nth-child(n+4) { display: none; }

/* 처음 세 개만 강조합니다 */
li:nth-child(-n+3) { font-weight: bold; }
```

### `:nth-child` 와 `:nth-of-type` 의 차이

```html
<div class="box">
  <h2>제목</h2>
  <p>첫 번째 문단</p>
  <p>두 번째 문단</p>
</div>
```

```css
.box p:first-child      { color: red; }   /* 아무것도 선택되지 않습니다 */
.box p:first-of-type    { color: blue; }  /* "첫 번째 문단" 이 선택됩니다 */
```

`:first-child` 는 "부모의 첫 번째 자식이면서 동시에 p 인 요소" 를 뜻합니다. 위 구조에서 첫 번째 자식은 `<h2>` 이므로 조건을 만족하는 요소가 없습니다.

`:first-of-type` 은 "같은 태그끼리 셌을 때 첫 번째" 를 뜻하므로 첫 번째 `<p>` 가 선택됩니다.

`:nth-of-type`, `:last-of-type`, `:only-of-type` 도 같은 방식으로 동작합니다.

### 폼 관련 의사 클래스

```css
input:checked          { /* 체크된 체크박스, 라디오 */ }
input:disabled         { /* 비활성화된 입력란 */ }
input:enabled          { /* 활성화된 입력란 */ }
input:required         { /* 필수 입력란 */ }
input:optional         { /* 선택 입력란 */ }
input:valid            { /* 검증을 통과한 입력란 */ }
input:invalid          { /* 검증에 실패한 입력란 */ }
input:user-invalid     { /* 사용자가 입력한 뒤 검증에 실패한 입력란 */ }
input:placeholder-shown { /* 안내 문구가 보이는 상태, 즉 비어 있는 상태 */ }
input:read-only        { /* 읽기 전용 */ }
select:in-range        { /* min, max 범위 안의 값 */ }
select:out-of-range    { /* 범위를 벗어난 값 */ }
```

`:checked` 를 형제 결합자와 조합하면 JavaScript 없이 토글 기능을 만들 수 있습니다.

```html
<input type="checkbox" id="toggle" class="toggle-input">
<label for="toggle">메뉴 열기</label>
<nav class="menu">...</nav>
```

```css
.toggle-input { display: none; }
.menu { display: none; }
.toggle-input:checked ~ .menu { display: block; }
```

### 그 밖의 의사 클래스

```css
/* 특정 조건을 만족하지 않는 요소 */
li:not(.active) { opacity: 0.6; }
input:not([type="hidden"]) { display: block; }

/* 여러 조건 가운데 하나라도 만족하는 요소. 명시도는 가장 높은 인자를 따릅니다 */
:is(h1, h2, h3) a { color: inherit; }

/* :is 와 같지만 명시도를 0 으로 계산합니다 */
:where(h1, h2, h3) a { color: inherit; }

/* 특정 자손을 포함하는 요소를 선택합니다 */
.card:has(img) { padding-top: 0; }
label:has(input:checked) { font-weight: bold; }

/* 링크로 이동해 현재 대상이 된 요소 */
section:target { background: #fffbe6; }

/* 루트 요소. 보통 html 입니다. CSS 변수를 선언하는 자리로 쓰입니다 */
:root { --main-color: #06c; }

/* 내용이 완전히 비어 있는 요소 */
p:empty { display: none; }
```

`:has()` 는 부모를 자식의 조건으로 선택하는 기능이며, 오랫동안 CSS 에 없다가 최근에 추가되었습니다. 주요 브라우저의 최신 버전에서 지원됩니다.

`:not()` 안에는 여러 선택자를 쉼표로 나열할 수 있습니다.

```css
button:not(.primary, .danger) { background: #eee; }
```

## 의사 요소

의사 요소(pseudo-element)는 요소의 특정 **부분**을 선택하거나 존재하지 않는 요소를 만들어 냅니다. 콜론 두 개로 시작합니다. 콜론 하나로 써도 대부분의 브라우저가 인식하지만, 의사 클래스와 구분하기 위해 두 개를 쓰는 편이 권장됩니다.

### `::before` 와 `::after`

요소의 내용 앞뒤에 새로운 내용을 만들어 넣습니다. `content` 속성이 반드시 있어야 하며, 없으면 아무것도 표시되지 않습니다.

```css
.required::after {
  content: " *";
  color: red;
}

.external::after {
  content: " ↗";
  font-size: 0.8em;
}

/* 내용 없이 도형만 만들 때는 빈 문자열을 지정합니다 */
.divider::before {
  content: "";
  display: block;
  width: 40px;
  height: 3px;
  background: #06c;
  margin-bottom: 12px;
}

/* 속성 값을 가져와 표시할 수 있습니다 */
a[href^="http"]::after {
  content: " (" attr(href) ")";
  font-size: 12px;
  color: #999;
}
```

`::before` 와 `::after` 로 만든 내용은 실제 HTML 에 존재하지 않습니다. 화면에는 보이지만 복사되지 않고, 스크린 리더가 읽지 않는 경우도 있습니다. **의미가 있는 내용은 HTML 에 넣어야 하고**, 의사 요소는 장식에만 사용하시기 바랍니다.

`<img>` 나 `<input>` 처럼 내용을 가질 수 없는 빈 요소에는 `::before` 와 `::after` 를 적용할 수 없습니다.

### 그 밖의 의사 요소

```css
/* 첫 글자를 크게 만듭니다 */
p::first-letter {
  font-size: 3em;
  float: left;
  line-height: 1;
  margin-right: 4px;
}

/* 첫 줄에만 적용합니다 */
p::first-line { font-weight: bold; }

/* 드래그로 선택한 부분의 색을 바꿉니다 */
::selection {
  background: #06c;
  color: #fff;
}

/* placeholder 문구의 스타일을 바꿉니다 */
input::placeholder {
  color: #aaa;
  font-style: italic;
}

/* 목록의 기호 부분을 선택합니다 */
li::marker {
  color: #06c;
  font-weight: bold;
}

/* 파일 선택 버튼의 스타일을 바꿉니다 */
input[type="file"]::file-selector-button {
  padding: 6px 12px;
  border: 1px solid #ccc;
  background: #fff;
}
```

## 선택자 조합 예시

실무에서 자주 쓰이는 조합입니다.

```css
/* 메뉴의 마지막 항목만 구분선 제거 */
.menu li:not(:last-child) {
  border-right: 1px solid #ddd;
}

/* 표의 짝수 행에 배경색 */
tbody tr:nth-child(even) {
  background: #fafafa;
}

/* 카드 목록에서 세 번째마다 오른쪽 여백 제거 */
.card:nth-child(3n) {
  margin-right: 0;
}

/* 체크된 체크박스의 label 을 굵게 */
input[type="checkbox"]:checked + label {
  font-weight: bold;
}

/* 이미지가 있는 카드만 다르게 처리 */
.card:has(img) .card__body {
  padding-top: 8px;
}

/* 비어 있지 않은 입력란에만 테두리 색 적용 */
input:not(:placeholder-shown) {
  border-color: #06c;
}

/* 첫 문단만 크게 */
article > p:first-of-type {
  font-size: 1.15em;
  color: #444;
}
```

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>선택자 실습</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: sans-serif; max-width: 640px; margin: 40px auto; padding: 0 20px; }

    /* 태그 선택자 */
    h2 { color: #1a4f8a; }

    /* 클래스 선택자 */
    .card {
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 16px;
      margin-bottom: 12px;
    }

    /* 결합 선택자: 두 클래스를 모두 가진 요소 */
    .card.featured { border-color: #f60; background: #fff8f0; }

    /* 자식 결합자 */
    .list > li { padding: 8px 0; }

    /* 인접 형제: 항목 사이에만 선 */
    .list > li + li { border-top: 1px solid #eee; }

    /* 구조 의사 클래스 */
    .list li:nth-child(odd) { background: #fafafa; }
    .list li:first-child { font-weight: bold; }

    /* 부정 의사 클래스 */
    .list li:not(.done) { color: #333; }
    .list li.done { color: #999; text-decoration: line-through; }

    /* 속성 선택자 */
    a[href^="http"]::after { content: " ↗"; font-size: 0.8em; color: #888; }
    a[href$=".pdf"]::after { content: " (PDF)"; color: #c00; }

    /* 의사 요소로 장식 만들기 */
    h2::before {
      content: "";
      display: inline-block;
      width: 6px; height: 18px;
      background: #1a4f8a;
      margin-right: 8px;
      vertical-align: -3px;
    }

    /* 폼 상태 */
    input:focus-visible { outline: 3px solid #06c; outline-offset: 2px; }
    input:not(:placeholder-shown) { border-color: #06c; }
    input:user-invalid { border-color: #c00; background: #fff5f5; }

    /* :checked 로 만든 토글 */
    #more-toggle { display: none; }
    .more-content { display: none; padding: 12px; background: #f5f5f5; }
    #more-toggle:checked ~ .more-content { display: block; }
    .toggle-label { cursor: pointer; color: #06c; text-decoration: underline; }
  </style>
</head>
<body>
  <h2>할 일 목록</h2>
  <ul class="list">
    <li>선택자 익히기</li>
    <li class="done">HTML 기초 복습</li>
    <li>박스 모델 학습</li>
    <li>Flexbox 실습</li>
  </ul>

  <h2>카드</h2>
  <div class="card">일반 카드입니다.</div>
  <div class="card featured">강조된 카드입니다.</div>

  <h2>링크</h2>
  <p>
    <a href="https://example.com">외부 사이트</a> ·
    <a href="guide.pdf">안내문</a> ·
    <a href="about.html">내부 페이지</a>
  </p>

  <h2>입력</h2>
  <p><input type="email" placeholder="이메일을 입력하세요" required></p>

  <h2>더 보기</h2>
  <input type="checkbox" id="more-toggle">
  <label for="more-toggle" class="toggle-label">내용 펼치기</label>
  <div class="more-content">
    <p>체크박스와 형제 결합자만으로 만든 토글입니다.</p>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`.a.b` 와 `.a .b` 를 혼동합니다.** 공백 하나로 의미가 완전히 달라집니다.
2. **`:first-child` 를 `:first-of-type` 대신 씁니다.** 앞에 다른 태그가 있으면 선택되지 않습니다.
3. **`::before` 와 `::after` 에 `content` 를 빠뜨립니다.** 아무것도 표시되지 않습니다.
4. **`::before` 를 `<img>` 에 적용합니다.** 빈 요소에는 적용되지 않습니다.
5. **링크 의사 클래스의 순서를 지키지 않습니다.** link, visited, hover, active 순으로 써야 합니다.
6. **선택자를 필요 이상으로 길게 씁니다.** `body div.wrap ul.list li a` 처럼 쓰면 명시도가 높아져 나중에 덮어쓰기 어렵고 구조 변경에도 취약합니다. `.list a` 정도로 충분합니다.
7. **의사 요소로 의미 있는 내용을 넣습니다.** 복사되지 않고 보조 기술이 읽지 않을 수 있습니다.
8. **`nth-child` 의 인덱스를 0 부터 세는 것으로 착각합니다.** 1 부터 시작합니다.

## 연습 과제

1. 항목 다섯 개짜리 목록을 만들고 홀수 번째, 첫 번째, 마지막, 뒤에서 두 번째 항목에 각각 다른 색을 적용하시기 바랍니다.
2. `.a.b`, `.a .b`, `.a > .b`, `.a + .b`, `.a ~ .b` 를 모두 사용하는 HTML 구조를 만들고 각각 어느 요소가 선택되는지 확인하시기 바랍니다.
3. `<h2>` 다음에 오는 첫 번째 `<p>` 만 굵게 만드시기 바랍니다.
4. PDF 링크와 외부 링크에 각각 다른 표시가 자동으로 붙게 만드시기 바랍니다.
5. 체크박스와 `:checked` 만 사용해 JavaScript 없이 접었다 펴지는 영역을 만드시기 바랍니다.
6. `:first-child` 로는 선택되지 않지만 `:first-of-type` 으로는 선택되는 구조를 직접 만들어 차이를 확인하시기 바랍니다.

## 관련 페이지

- [09. CSS 적용 방법과 기본 문법](09-CSS-Basics)
- [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity)
- [05. 폼(입력 양식)](05-HTML-Forms)
