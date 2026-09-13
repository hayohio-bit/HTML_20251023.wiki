# 05. 폼(입력 양식)

폼(form)은 사용자가 입력한 값을 받아 서버로 보내는 영역입니다. 로그인, 회원가입, 검색, 주문서가 모두 폼으로 만들어집니다. 이 페이지에서는 폼을 구성하는 요소 전체와 입력 검증 방법을 다룹니다.

## `<form>` 요소

입력 요소들을 감싸는 컨테이너입니다.

```html
<form action="/signup" method="post">
  <!-- 입력 요소들 -->
  <button type="submit">가입하기</button>
</form>
```

| 속성 | 설명 |
| --- | --- |
| `action` | 입력값을 전송할 주소입니다. 생략하면 현재 페이지로 보냅니다 |
| `method` | 전송 방식입니다. `get` 또는 `post` 를 지정합니다 |
| `enctype` | 데이터의 인코딩 방식입니다. 파일 업로드 시 지정이 필요합니다 |
| `novalidate` | 브라우저의 기본 검증을 끕니다 |
| `autocomplete` | `off` 를 지정하면 자동 완성을 끕니다 |
| `target` | 응답을 표시할 위치입니다. `_blank` 등을 지정합니다 |

### GET 과 POST 의 차이

| 항목 | GET | POST |
| --- | --- | --- |
| 데이터 위치 | 주소창의 쿼리 문자열 | 요청 본문(body) |
| 주소창 노출 | 값이 그대로 보입니다 | 보이지 않습니다 |
| 길이 제한 | 브라우저와 서버가 정한 제한이 있습니다 | 사실상 제한이 없습니다 |
| 즐겨찾기 | 결과를 저장할 수 있습니다 | 저장할 수 없습니다 |
| 적합한 용도 | 검색, 목록 필터 | 로그인, 회원가입, 파일 업로드 |

GET 방식으로 전송하면 주소창이 `/search?keyword=html&page=2` 형태가 됩니다. `?` 뒤부터가 쿼리 문자열이며, `이름=값` 쌍을 `&` 로 이어 붙입니다. 이때 각 값의 이름은 입력 요소의 `name` 속성에서 가져옵니다.

비밀번호처럼 노출되면 안 되는 값에는 GET 을 쓰면 안 됩니다. 주소창, 브라우저 방문 기록, 서버 접근 로그에 값이 그대로 남습니다.

### 파일 업로드 시의 enctype

파일을 올리려면 `method="post"` 와 함께 `enctype="multipart/form-data"` 를 지정해야 합니다.

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="photo">
  <button type="submit">업로드</button>
</form>
```

## `<input>` 요소

가장 많이 쓰이는 입력 요소입니다. `type` 속성 값에 따라 완전히 다른 모양과 동작을 가집니다.

### 공통 속성

| 속성 | 설명 |
| --- | --- |
| `type` | 입력의 종류 |
| `name` | 서버로 전송될 때 사용되는 이름입니다. 없으면 값이 전송되지 않습니다 |
| `value` | 입력 요소의 값 또는 초기값 |
| `placeholder` | 비어 있을 때 흐리게 표시되는 안내 문구 |
| `required` | 값을 반드시 입력해야 함 |
| `disabled` | 비활성화합니다. 값이 전송되지 않습니다 |
| `readonly` | 수정할 수 없지만 값은 전송됩니다 |
| `autofocus` | 페이지가 열릴 때 자동으로 커서가 놓입니다 |
| `autocomplete` | 자동 완성 동작을 제어합니다 |
| `maxlength` / `minlength` | 최대 / 최소 글자 수 |
| `pattern` | 값이 만족해야 할 정규식 |

`name` 은 특히 중요합니다. 서버는 `name` 을 열쇠로 삼아 값을 구분하므로, `name` 이 없는 입력 요소의 값은 전송 자체가 되지 않습니다.

`disabled` 와 `readonly` 의 차이를 정리하면 다음과 같습니다.

| 항목 | `disabled` | `readonly` |
| --- | --- | --- |
| 수정 가능 여부 | 불가능 | 불가능 |
| 값 전송 | 전송되지 않습니다 | 전송됩니다 |
| 포커스 이동 | 받을 수 없습니다 | 받을 수 있습니다 |
| 표시 | 회색으로 흐려집니다 | 평소와 같습니다 |

### 텍스트 계열 type

```html
<!-- 한 줄 텍스트. 기본값입니다 -->
<input type="text" name="username" placeholder="아이디를 입력하세요">

<!-- 비밀번호. 입력값이 가려집니다 -->
<input type="password" name="pw" minlength="8">

<!-- 이메일. 형식 검사와 모바일 전용 키보드가 제공됩니다 -->
<input type="email" name="email" required>

<!-- 전화번호. 형식 검사는 없고 숫자 키패드만 제공됩니다 -->
<input type="tel" name="phone" pattern="[0-9]{3}-[0-9]{4}-[0-9]{4}">

<!-- 주소. http:// 등의 형식을 검사합니다 -->
<input type="url" name="homepage">

<!-- 검색. 브라우저에 따라 지우기 버튼이 표시됩니다 -->
<input type="search" name="q">
```

`type="password"` 는 화면에 값을 가릴 뿐 전송 과정을 암호화하지 않습니다. 실제 보안은 HTTPS 통신과 서버 측 처리로 확보해야 합니다.

### 숫자와 범위

```html
<!-- 숫자 입력. 위아래 화살표가 표시됩니다 -->
<input type="number" name="quantity" min="1" max="99" step="1" value="1">

<!-- 슬라이더 -->
<input type="range" name="volume" min="0" max="100" step="5" value="50">
```

| 속성 | 설명 |
| --- | --- |
| `min` | 최솟값 |
| `max` | 최댓값 |
| `step` | 증감 단위입니다. `any` 를 지정하면 제한이 없습니다 |

`type="range"` 는 현재 값이 화면에 표시되지 않습니다. 값을 보여 주려면 `<output>` 요소와 JavaScript 를 함께 사용해야 합니다.

### 날짜와 시각

```html
<input type="date" name="birthday">              <!-- 2026-09-14 -->
<input type="time" name="meeting">               <!-- 14:30 -->
<input type="datetime-local" name="reserve">     <!-- 2026-09-14T14:30 -->
<input type="month" name="period">               <!-- 2026-09 -->
<input type="week" name="week">                  <!-- 2026-W37 -->
```

날짜 선택기의 모양은 브라우저와 운영체제마다 다릅니다. 모든 환경에서 같은 모양을 원한다면 JavaScript 기반 달력 라이브러리를 사용해야 합니다.

### 선택 계열

#### 라디오 버튼

여러 항목 가운데 하나만 고르게 합니다. **같은 `name` 값을 가진 것끼리 하나의 그룹**이 되며, 이 규칙을 놓치면 여러 개가 동시에 선택됩니다.

```html
<fieldset>
  <legend>성별</legend>
  <input type="radio" id="male" name="gender" value="male" checked>
  <label for="male">남성</label>

  <input type="radio" id="female" name="gender" value="female">
  <label for="female">여성</label>
</fieldset>
```

`checked` 는 처음부터 선택된 상태로 표시하는 불리언 속성입니다. `value` 는 화면에 보이지 않으며 서버로 전송되는 실제 값입니다. 라디오 버튼에 `value` 를 지정하지 않으면 선택 여부와 관계없이 `on` 이라는 값이 전송됩니다.

#### 체크박스

여러 항목을 동시에 고를 수 있습니다.

```html
<fieldset>
  <legend>관심 분야</legend>
  <input type="checkbox" id="html" name="interest" value="html">
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="interest" value="css" checked>
  <label for="css">CSS</label>

  <input type="checkbox" id="js" name="interest" value="js">
  <label for="js">JavaScript</label>
</fieldset>
```

같은 `name` 을 쓰면 여러 값이 하나의 이름으로 함께 전송됩니다. 서버 측에서 배열로 받게 됩니다.

체크박스는 체크하지 않으면 아무 값도 전송되지 않습니다. 체크 해제 상태를 서버에 명시적으로 알려야 한다면 같은 이름의 `type="hidden"` 을 앞에 두는 방법을 사용합니다.

### 그 밖의 type

```html
<!-- 색상 선택기 -->
<input type="color" name="theme" value="#0066cc">

<!-- 파일 선택 -->
<input type="file" name="photo" accept="image/*" multiple>

<!-- 화면에 보이지 않는 값. 서버로 함께 보낼 정보를 담습니다 -->
<input type="hidden" name="csrf_token" value="abc123">

<!-- 전송 버튼 -->
<input type="submit" value="보내기">

<!-- 입력값 초기화 버튼 -->
<input type="reset" value="다시 작성">

<!-- 기본 동작이 없는 버튼. JavaScript 로 동작을 붙입니다 -->
<input type="button" value="계산하기">

<!-- 이미지 형태의 전송 버튼 -->
<input type="image" src="send.png" alt="전송">
```

`accept` 속성은 선택 가능한 파일 종류를 제한합니다.

```html
<input type="file" accept=".pdf,.docx">        <!-- 확장자로 지정 -->
<input type="file" accept="image/png">          <!-- MIME 타입으로 지정 -->
<input type="file" accept="image/*">            <!-- 모든 이미지 -->
<input type="file" accept="image/*" capture="environment">  <!-- 모바일에서 후면 카메라 실행 -->
```

`accept` 는 파일 선택 창의 필터일 뿐이며 사용자가 우회할 수 있습니다. 실제 검증은 반드시 서버에서 수행해야 합니다.

`type="reset"` 은 사용자가 실수로 눌러 작성 내용을 모두 잃게 만드는 경우가 많아 최근에는 잘 쓰지 않습니다.

## `<label>` 요소

입력 요소에 이름표를 붙입니다. 폼을 만들 때 가장 중요한 요소 가운데 하나입니다.

```html
<!-- 방법 1: for 와 id 를 연결합니다 -->
<label for="email">이메일</label>
<input type="email" id="email" name="email">

<!-- 방법 2: label 안에 input 을 넣습니다 -->
<label>
  이메일
  <input type="email" name="email">
</label>
```

label 을 연결하면 다음 효과가 생깁니다. 이름표를 클릭해도 입력란에 커서가 놓이며, 체크박스와 라디오 버튼은 글자를 눌러도 선택됩니다. 작은 원과 사각형을 정확히 눌러야 하는 불편이 사라집니다. 스크린 리더가 입력란에 도달했을 때 무엇을 입력하는 칸인지 읽어 줍니다.

`for` 속성의 값은 대상 요소의 `id` 와 정확히 일치해야 합니다. `name` 이 아니라 `id` 라는 점에 주의하시기 바랍니다.

`placeholder` 로 label 을 대신하면 안 됩니다. 값을 입력하는 순간 안내 문구가 사라져 무엇을 입력하는 칸인지 알 수 없게 되고, 흐린 회색 글자는 명도 대비가 낮아 읽기 어렵습니다.

## `<textarea>` 여러 줄 입력

```html
<label for="message">문의 내용</label>
<textarea id="message" name="message" rows="5" cols="40" maxlength="500"
          placeholder="문의하실 내용을 입력하세요"></textarea>
```

| 속성 | 설명 |
| --- | --- |
| `rows` | 표시할 줄 수 |
| `cols` | 표시할 글자 수(가로 폭) |
| `maxlength` | 최대 입력 글자 수 |
| `wrap` | 줄바꿈 처리 방식(`soft` 또는 `hard`) |

`<input>` 과 달리 `value` 속성이 없습니다. 초기값은 여는 태그와 닫는 태그 사이에 넣습니다. 이때 태그 사이의 줄바꿈과 공백이 그대로 값이 되므로, 초기값이 없다면 `<textarea></textarea>` 처럼 붙여서 써야 합니다.

크기는 `rows` 와 `cols` 보다 CSS 의 `width` 와 `height` 로 지정하는 편이 정확합니다. 사용자가 크기를 조절하지 못하게 하려면 `resize: none` 을 지정합니다.

```css
textarea {
  width: 100%;
  height: 150px;
  resize: vertical;   /* none, both, horizontal 도 지정할 수 있습니다 */
}
```

## `<select>` 드롭다운 목록

```html
<label for="city">도시</label>
<select id="city" name="city">
  <option value="">선택하세요</option>
  <option value="seoul">서울</option>
  <option value="busan" selected>부산</option>
  <option value="jeju">제주</option>
</select>
```

| 속성 | 대상 | 설명 |
| --- | --- | --- |
| `multiple` | select | 여러 개를 선택할 수 있게 합니다 |
| `size` | select | 한 번에 보일 항목 수입니다. 2 이상이면 목록 상자로 표시됩니다 |
| `selected` | option | 처음부터 선택된 상태로 만듭니다 |
| `disabled` | option | 선택할 수 없게 만듭니다 |
| `value` | option | 전송될 값입니다. 생략하면 화면의 글자가 값이 됩니다 |

첫 번째 항목을 `value=""` 인 안내 문구로 두고 `required` 를 함께 지정하면, 아무것도 고르지 않은 상태를 검증으로 걸러낼 수 있습니다.

### `<optgroup>` 항목 그룹

```html
<select name="course">
  <optgroup label="프론트엔드">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
  </optgroup>
  <optgroup label="백엔드">
    <option value="node">Node.js</option>
    <option value="spring">Spring</option>
  </optgroup>
</select>
```

`label` 속성의 값이 그룹 제목으로 표시되며, 이 제목 자체는 선택할 수 없습니다.

### `<datalist>` 추천 목록이 있는 입력란

직접 입력도 가능하면서 추천 항목을 보여 줍니다. `select` 와 달리 목록에 없는 값도 입력할 수 있습니다.

```html
<label for="browser">사용하는 브라우저</label>
<input type="text" id="browser" name="browser" list="browsers">
<datalist id="browsers">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Safari">
  <option value="Edge">
</datalist>
```

`<input>` 의 `list` 속성 값과 `<datalist>` 의 `id` 가 일치해야 연결됩니다.

## `<button>` 요소

```html
<button type="submit">전송</button>
<button type="reset">초기화</button>
<button type="button">계산</button>
```

`type` 을 생략하면 폼 안에서는 `submit` 으로 동작합니다. 단순히 클릭 동작만 붙이려던 버튼이 페이지를 새로고침시키는 원인이 대부분 여기에 있습니다. 전송이 목적이 아니라면 `type="button"` 을 명시하시기 바랍니다.

`<input type="submit">` 과 `<button type="submit">` 의 차이는 다음과 같습니다. `<button>` 은 여는 태그와 닫는 태그 사이에 다른 요소를 넣을 수 있어서 아이콘과 글자를 함께 배치할 수 있습니다. `<input>` 은 `value` 속성의 글자만 표시할 수 있습니다.

```html
<button type="submit">
  <img src="icon-send.svg" alt=""> 메시지 보내기
</button>
```

## `<fieldset>` 과 `<legend>`

관련된 입력 요소들을 하나의 묶음으로 만듭니다. 브라우저는 테두리를 그리고 `<legend>` 의 내용을 테두리 위에 표시합니다.

```html
<fieldset>
  <legend>배송지 정보</legend>
  <label for="addr">주소</label>
  <input type="text" id="addr" name="addr">
  <label for="zip">우편번호</label>
  <input type="text" id="zip" name="zip">
</fieldset>
```

`<legend>` 는 `<fieldset>` 의 첫 번째 자식이어야 합니다. 라디오 버튼과 체크박스 그룹에서 특히 중요한데, 개별 label 만으로는 이 선택지들이 무엇에 대한 질문인지 알 수 없기 때문입니다. `<legend>성별</legend>` 이 있어야 스크린 리더가 "성별, 남성, 라디오 버튼" 처럼 읽어 줍니다.

`<fieldset>` 에 `disabled` 를 지정하면 안에 있는 모든 입력 요소가 한꺼번에 비활성화됩니다.

## 입력 검증

HTML 만으로 기본적인 검증을 할 수 있습니다. 조건을 만족하지 않으면 전송이 막히고 브라우저가 안내 메시지를 표시합니다.

```html
<form>
  <!-- 필수 입력 -->
  <input type="text" name="name" required>

  <!-- 글자 수 제한 -->
  <input type="password" name="pw" minlength="8" maxlength="20" required>

  <!-- 숫자 범위 -->
  <input type="number" name="age" min="19" max="100">

  <!-- 정규식 패턴. 전체가 일치해야 합니다 -->
  <input type="text" name="phone" pattern="\d{3}-\d{4}-\d{4}"
         title="010-1234-5678 형식으로 입력하세요">

  <!-- 형식 검사가 내장된 type -->
  <input type="email" name="email" required>

  <button type="submit">전송</button>
</form>
```

`pattern` 을 쓸 때는 `title` 속성에 원하는 형식을 적어 두시기 바랍니다. 검증에 실패하면 브라우저가 이 문구를 안내 메시지에 함께 표시합니다.

### 검증 상태에 따른 스타일

```css
input:required        { border-left: 3px solid #f60; }
input:valid           { border-color: #2a2; }
input:invalid         { border-color: #d22; }
input:focus:invalid   { background-color: #fff5f5; }

/* 사용자가 입력한 뒤에만 오류 표시를 하고 싶을 때 사용합니다 */
input:user-invalid    { border-color: #d22; }
```

`:invalid` 만 쓰면 페이지를 열자마자 비어 있는 필수 입력란이 모두 빨갛게 표시되어 사용자를 불안하게 만듭니다. `:user-invalid` 는 사용자가 값을 입력하고 포커스를 옮긴 뒤부터 적용되므로 더 적절합니다.

브라우저 검증은 사용자가 개발자 도구로 우회할 수 있습니다. **서버 측 검증을 반드시 함께 구현해야 합니다.** HTML 검증은 사용자 편의를 위한 1차 안내이며 보안 수단이 아닙니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>회원가입</title>
  <style>
    body { font-family: sans-serif; max-width: 520px; margin: 40px auto; }
    fieldset { border: 1px solid #ddd; margin-bottom: 20px; padding: 16px; }
    legend { font-weight: bold; padding: 0 6px; }
    .row { margin-bottom: 12px; }
    label { display: inline-block; width: 100px; vertical-align: top; }
    input[type="text"], input[type="email"], input[type="password"],
    select, textarea { width: 300px; padding: 6px; }
    textarea { height: 100px; resize: vertical; }
    button { padding: 10px 24px; }
    input:user-invalid { border: 1px solid #d22; }
  </style>
</head>
<body>
  <h1>회원가입</h1>

  <form action="/signup" method="post">
    <fieldset>
      <legend>계정 정보</legend>

      <div class="row">
        <label for="userid">아이디</label>
        <input type="text" id="userid" name="userid"
               required minlength="4" maxlength="16"
               pattern="[a-zA-Z0-9_]+"
               title="영문, 숫자, 밑줄만 사용할 수 있습니다">
      </div>

      <div class="row">
        <label for="pw">비밀번호</label>
        <input type="password" id="pw" name="pw" required minlength="8">
      </div>

      <div class="row">
        <label for="email">이메일</label>
        <input type="email" id="email" name="email" required>
      </div>
    </fieldset>

    <fieldset>
      <legend>추가 정보</legend>

      <div class="row">
        <label for="birth">생년월일</label>
        <input type="date" id="birth" name="birth">
      </div>

      <div class="row">
        <label for="city">거주 도시</label>
        <select id="city" name="city" required>
          <option value="">선택하세요</option>
          <optgroup label="수도권">
            <option value="seoul">서울</option>
            <option value="incheon">인천</option>
          </optgroup>
          <optgroup label="영남권">
            <option value="busan">부산</option>
            <option value="daegu">대구</option>
          </optgroup>
        </select>
      </div>

      <div class="row">
        <span style="display:inline-block; width:100px; vertical-align:top;">관심 분야</span>
        <span>
          <input type="checkbox" id="c-html" name="interest" value="html">
          <label for="c-html" style="width:auto;">HTML</label>
          <input type="checkbox" id="c-css" name="interest" value="css">
          <label for="c-css" style="width:auto;">CSS</label>
          <input type="checkbox" id="c-js" name="interest" value="js">
          <label for="c-js" style="width:auto;">JavaScript</label>
        </span>
      </div>

      <div class="row">
        <label for="intro">자기소개</label>
        <textarea id="intro" name="intro" maxlength="300"
                  placeholder="300자 이내로 작성해 주세요"></textarea>
      </div>
    </fieldset>

    <fieldset>
      <legend>약관 동의</legend>
      <input type="checkbox" id="agree" name="agree" value="y" required>
      <label for="agree" style="width:auto;">이용약관에 동의합니다 (필수)</label>
    </fieldset>

    <input type="hidden" name="source" value="web">
    <button type="submit">가입하기</button>
    <button type="button">취소</button>
  </form>
</body>
</html>
```

## 자주 하는 실수

1. **`name` 을 빠뜨립니다.** 화면에는 정상으로 보이지만 서버로 값이 전송되지 않습니다. 폼이 동작하지 않을 때 가장 먼저 확인할 항목입니다.
2. **라디오 버튼의 `name` 을 서로 다르게 지정합니다.** 그룹이 형성되지 않아 여러 개가 동시에 선택됩니다.
3. **`label` 의 `for` 에 `name` 값을 씁니다.** `id` 와 연결해야 합니다.
4. **`id` 를 페이지 안에서 중복 사용합니다.** label 이 엉뚱한 입력란과 연결됩니다.
5. **`<button>` 에 `type` 을 지정하지 않습니다.** 폼 안에서 기본값이 `submit` 이므로 페이지가 새로고침됩니다.
6. **`placeholder` 로 `label` 을 대신합니다.** 값을 입력하면 안내가 사라지고 접근성도 떨어집니다.
7. **`<textarea>` 안에 줄바꿈과 들여쓰기를 넣습니다.** 그 공백이 초기값이 되어 검증이나 글자 수 계산이 어긋납니다.
8. **HTML 검증만 믿습니다.** 개발자 도구에서 `required` 를 지우면 그대로 전송됩니다. 서버 검증이 반드시 필요합니다.
9. **파일 업로드 폼에 `enctype` 을 지정하지 않습니다.** 파일 이름만 전송되고 내용은 전달되지 않습니다.

## 연습 과제

1. 로그인 폼을 만드시기 바랍니다. 아이디와 비밀번호는 필수이고, 비밀번호는 8자 이상이어야 합니다.
2. `input` 의 모든 `type` 을 한 페이지에 나열하고 브라우저에서 어떤 모양으로 표시되는지 직접 확인하시기 바랍니다. Chrome 과 다른 브라우저에서 각각 열어 차이를 비교하시기 바랍니다.
3. 라디오 버튼 세 개를 만들고 `name` 을 서로 다르게 지정했을 때와 같게 지정했을 때의 동작 차이를 확인하시기 바랍니다.
4. `label` 을 연결한 체크박스와 연결하지 않은 체크박스를 나란히 두고, 글자를 클릭했을 때의 차이를 확인하시기 바랍니다.
5. `method="get"` 으로 폼을 전송한 뒤 주소창이 어떻게 바뀌는지 관찰하시기 바랍니다. `name` 과 값이 어떻게 조합되는지 확인할 수 있습니다.
6. 위 종합 예시의 회원가입 폼을 참고해 주문서 폼을 직접 만드시기 바랍니다.

## 관련 페이지

- [03. 목록과 표](03-HTML-Lists-and-Tables)
- [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility)
- [10. 선택자](10-CSS-Selectors)
