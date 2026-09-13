# 08. 전역 속성과 웹 접근성

이 페이지에서는 모든 HTML 요소에 붙일 수 있는 전역 속성(global attribute)과, 장애가 있는 사용자도 웹을 이용할 수 있게 만드는 웹 접근성의 기본을 다룹니다.

## 전역 속성

전역 속성은 어떤 태그에나 사용할 수 있는 속성입니다.

### `id`

문서 안에서 요소를 유일하게 식별하는 이름입니다.

```html
<section id="intro">...</section>
```

지켜야 할 규칙은 다음과 같습니다. 한 문서 안에서 같은 값을 두 번 쓸 수 없습니다. 공백을 포함할 수 없습니다. 숫자로 시작하지 않는 편이 안전합니다. CSS 선택자에서 숫자로 시작하는 값을 다루기 번거롭기 때문입니다.

`id` 는 다음 세 가지 용도로 쓰입니다. 앵커 링크의 목적지(`href="#intro"`), `<label for="">` 와 입력 요소의 연결, JavaScript 에서 요소를 찾는 기준입니다.

CSS 를 적용할 목적으로 `id` 를 쓰는 방식은 권장되지 않습니다. `id` 선택자는 명시도가 매우 높아 나중에 스타일을 덮어쓰기 어렵기 때문입니다. 자세한 내용은 [11. 우선순위와 상속](11-CSS-Cascade-and-Specificity) 에서 다룹니다.

### `class`

요소를 분류하는 이름입니다. `id` 와 달리 여러 요소가 같은 값을 가질 수 있고, 하나의 요소가 여러 값을 가질 수도 있습니다. 값은 공백으로 구분합니다.

```html
<button class="btn btn-primary btn-large">저장</button>
```

위 버튼은 `btn`, `btn-primary`, `btn-large` 세 개의 클래스를 가집니다. CSS 에서 `.btn`, `.btn-primary`, `.btn-large` 로 각각 선택할 수 있으며, 공통 스타일과 개별 스타일을 나누어 관리할 수 있습니다.

### `style`

해당 요소에만 CSS 를 직접 지정합니다.

```html
<p style="color: red; font-size: 18px;">경고 문구</p>
```

명시도가 높아 다른 CSS 로 덮어쓰기 어렵고, 같은 스타일을 여러 요소에 적용할 때 중복이 발생합니다. 값이 JavaScript 로 계산되어야 하는 경우가 아니라면 외부 CSS 파일에 작성하시기 바랍니다.

### `title`

마우스를 올렸을 때 표시되는 추가 설명입니다.

```html
<abbr title="Cascading Style Sheets">CSS</abbr>
```

`title` 은 마우스를 올려야만 보이므로 터치 기기에서는 확인할 수 없고, 스크린 리더에 따라 읽지 않는 경우도 있습니다. 중요한 정보를 `title` 에만 담으면 안 됩니다. `<abbr>` 의 원어 표기처럼 부가적인 내용에만 사용하시기 바랍니다.

### `data-*` 사용자 정의 데이터

`data-` 로 시작하는 임의의 속성을 만들어 요소에 데이터를 붙일 수 있습니다.

```html
<button data-product-id="A-1024" data-price="12000">장바구니 담기</button>
```

JavaScript 에서는 `dataset` 으로 읽습니다. 이때 하이픈으로 구분된 이름이 낙타 표기법으로 변환됩니다.

```javascript
const btn = document.querySelector('button');
console.log(btn.dataset.productId);  // "A-1024"
console.log(btn.dataset.price);      // "12000"
```

CSS 에서도 속성 선택자로 활용할 수 있습니다.

```css
[data-state="loading"] { opacity: 0.5; pointer-events: none; }
```

`data-*` 속성의 값은 페이지 소스에 그대로 노출됩니다. 인증 정보나 비공개 데이터를 넣으면 안 됩니다.

### `hidden`

요소를 화면에서 숨깁니다. `display: none` 과 같은 효과이며 보조 기술도 읽지 않습니다.

```html
<div hidden>아직 표시하지 않는 영역</div>
```

CSS 로 `display` 값을 지정하면 `hidden` 속성이 무시됩니다. `div { display: block; }` 같은 규칙이 있으면 `hidden` 을 붙여도 보입니다.

### `tabindex`

키보드의 Tab 키로 이동할 수 있는 순서를 제어합니다.

| 값 | 동작 |
| --- | --- |
| `0` | 원래 순서대로 Tab 이동 대상에 포함시킵니다 |
| `-1` | Tab 으로는 도달할 수 없지만 JavaScript 로 포커스를 줄 수 있습니다 |
| `1` 이상 | 다른 요소보다 먼저 순서를 배정합니다 |

```html
<div tabindex="0" role="button">키보드로 접근 가능한 사용자 정의 버튼</div>
```

양수 값은 사용하지 않는 편이 좋습니다. 문서의 자연스러운 순서와 Tab 순서가 어긋나 사용자가 혼란을 겪습니다. 순서를 바꾸고 싶다면 HTML 의 작성 순서 자체를 바꾸시기 바랍니다.

### `contenteditable`

요소의 내용을 사용자가 직접 편집할 수 있게 합니다.

```html
<div contenteditable="true">이 글자를 클릭하면 수정할 수 있습니다.</div>
```

### `lang` 과 `dir`

```html
<html lang="ko">
<p>이 표현은 영어로 <span lang="en">accessibility</span> 라고 합니다.</p>
<p dir="rtl">아랍어처럼 오른쪽에서 왼쪽으로 읽는 문자에 사용합니다.</p>
```

문서의 일부가 다른 언어일 때 `lang` 을 지정하면 스크린 리더가 발음을 바꿔 읽습니다.

### `draggable`, `spellcheck`, `translate`

```html
<div draggable="true">끌어서 옮길 수 있는 요소</div>
<textarea spellcheck="false"></textarea>
<span translate="no">Anthropic</span>
```

## 웹 접근성

웹 접근성(web accessibility)이란 장애가 있는 사람을 포함해 누구나 웹 콘텐츠를 이용할 수 있게 만드는 일을 말합니다. 국내에서는 「지능정보화 기본법」에 따라 공공기관 웹사이트에 접근성 준수 의무가 있고, 민간에서도 준수 여부를 요구하는 경우가 늘고 있습니다.

접근성이 필요한 사용자는 시각장애인만이 아닙니다. 저시력자, 색각 이상자, 손 사용이 불편해 키보드만 쓰는 사람, 밝은 야외에서 화면을 보는 사람, 소리를 켤 수 없는 환경의 사람이 모두 해당됩니다.

### 접근성을 지키는 가장 확실한 방법

**의미에 맞는 HTML 태그를 쓰는 것**이 접근성의 90% 를 차지합니다. 버튼에는 `<button>`, 링크에는 `<a>`, 제목에는 `<h1>`~`<h6>`, 목록에는 `<ul>` 을 쓰면 브라우저가 키보드 조작, 포커스 표시, 보조 기술 안내를 모두 기본으로 제공합니다.

```html
<!-- 권장하지 않는 방식: 직접 만든 버튼 -->
<div class="btn" onclick="save()">저장</div>

<!-- 권장하는 방식 -->
<button type="button" onclick="save()">저장</button>
```

`<div>` 로 만든 버튼은 Tab 으로 도달할 수 없고, Enter 나 Space 키로 눌리지 않으며, 스크린 리더가 버튼이라고 알려 주지 않습니다. 이 세 가지를 모두 직접 구현하려면 `tabindex="0"`, `role="button"`, 키보드 이벤트 처리 코드가 필요합니다. `<button>` 을 쓰면 아무것도 하지 않아도 됩니다.

### 대체 텍스트 제공

이미지, 아이콘, 영상처럼 텍스트가 아닌 콘텐츠에는 같은 정보를 전달하는 텍스트를 제공해야 합니다.

```html
<img src="graph.png" alt="2026년 매출이 전년 대비 20% 증가한 그래프">
<img src="line.png" alt="">                      <!-- 장식용 -->
<svg aria-hidden="true">...</svg>                 <!-- 장식용 아이콘 -->
<video><track kind="captions" src="ko.vtt" srclang="ko"></video>
```

### 키보드로만 조작하기

마우스 없이 Tab, Shift+Tab, Enter, Space, 방향키만으로 모든 기능을 사용할 수 있어야 합니다.

확인 방법은 간단합니다. 마우스를 치우고 Tab 키만으로 자신이 만든 페이지를 처음부터 끝까지 이동해 보시기 바랍니다. 다음 세 가지를 확인합니다. 모든 링크와 버튼에 도달할 수 있는지, 지금 어디에 포커스가 있는지 눈으로 확인되는지, 이동 순서가 화면의 배치와 일치하는지 확인합니다.

포커스 표시를 없애면 안 됩니다.

```css
/* 권장하지 않는 방식 */
*:focus { outline: none; }

/* 권장하는 방식: 기본 표시가 마음에 들지 않으면 다른 표시로 대체합니다 */
:focus-visible {
  outline: 3px solid #0066cc;
  outline-offset: 2px;
}
```

`:focus-visible` 은 키보드로 이동해 왔을 때만 적용되고 마우스 클릭 시에는 적용되지 않는 의사 클래스입니다. 마우스 사용자에게는 테두리를 보이지 않으면서 키보드 사용자에게는 위치를 알려 줄 수 있습니다.

### 색상만으로 정보를 전달하지 않기

색각 이상이 있는 사람은 특정 색의 조합을 구분하지 못합니다. 색 외에 다른 단서를 함께 제공해야 합니다.

```html
<!-- 권장하지 않는 방식: 빨간 글씨만으로 오류를 표시합니다 -->
<p style="color: red;">이메일 형식이 올바르지 않습니다</p>

<!-- 권장하는 방식: 아이콘과 문구를 함께 제공합니다 -->
<p class="error"><span aria-hidden="true">⚠</span> 오류: 이메일 형식이 올바르지 않습니다</p>
```

### 명도 대비 확보

글자와 배경의 밝기 차이가 충분해야 합니다. 웹 콘텐츠 접근성 지침(WCAG) 2.1 의 AA 등급 기준은 다음과 같습니다.

| 대상 | 최소 명도 대비 |
| --- | --- |
| 일반 텍스트 | 4.5 : 1 |
| 큰 텍스트(18pt 이상 또는 굵은 14pt 이상) | 3 : 1 |
| 사용자 인터페이스 요소, 그래픽 | 3 : 1 |

Chrome 개발자 도구에서 색상 값을 클릭하면 명도 대비 값이 표시되므로 별도 도구 없이 확인할 수 있습니다.

### 확대해도 사용할 수 있게 하기

브라우저 확대 기능으로 200% 까지 키워도 내용이 잘리거나 겹치지 않아야 합니다. 다음 설정은 사용자의 확대를 막으므로 지정하지 않아야 합니다.

```html
<!-- 사용하지 않아야 하는 설정 -->
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
```

## ARIA

ARIA(Accessible Rich Internet Applications)는 HTML 만으로 표현할 수 없는 역할과 상태를 보조 기술에 전달하는 속성 모음입니다.

### ARIA 의 제1규칙

**의미에 맞는 HTML 요소가 있다면 ARIA 를 쓰지 말고 그 요소를 쓰십시오.** ARIA 는 표시를 바꿀 뿐 실제 동작을 만들어 주지 않습니다. `role="button"` 을 붙여도 Enter 키로 눌리지는 않습니다. 잘못 사용한 ARIA 는 아예 쓰지 않은 것보다 나쁩니다.

### `aria-label`

요소에 이름을 부여합니다. 화면에 보이는 글자가 없는 경우에 사용합니다.

```html
<button aria-label="메뉴 열기">
  <svg aria-hidden="true">...</svg>
</button>

<nav aria-label="주 메뉴">...</nav>
```

### `aria-labelledby` 와 `aria-describedby`

다른 요소의 텍스트를 이름이나 설명으로 사용합니다. 값에는 대상 요소의 `id` 를 적습니다.

```html
<h2 id="billing">결제 정보</h2>
<section aria-labelledby="billing">
  ...
</section>

<label for="pw">비밀번호</label>
<input type="password" id="pw" aria-describedby="pw-help">
<p id="pw-help">영문, 숫자, 특수문자를 포함해 8자 이상 입력하세요.</p>
```

`aria-labelledby` 는 요소의 이름을, `aria-describedby` 는 추가 설명을 지정합니다. 스크린 리더는 이름을 먼저 읽고 설명을 나중에 읽습니다.

### 상태를 나타내는 속성

```html
<!-- 펼침 상태 -->
<button aria-expanded="false" aria-controls="menu">메뉴</button>
<ul id="menu" hidden>...</ul>

<!-- 현재 선택된 항목 -->
<a href="/css" aria-current="page">CSS</a>

<!-- 비활성 상태 -->
<button aria-disabled="true">전송</button>

<!-- 오류 상태 -->
<input type="email" aria-invalid="true" aria-describedby="email-error">
<p id="email-error">올바른 이메일 형식이 아닙니다.</p>

<!-- 보조 기술에서 숨기기 -->
<span aria-hidden="true">→</span>
```

`aria-expanded` 처럼 상태를 나타내는 속성은 **상태가 바뀔 때 JavaScript 로 값을 함께 바꿔야** 합니다. 값을 고정해 두면 실제 화면과 보조 기술이 전달하는 정보가 어긋나 오히려 혼란을 줍니다.

### `aria-live` 동적 변경 알림

JavaScript 로 화면 내용이 바뀌었을 때 스크린 리더에 알립니다. 페이지를 새로 고치지 않고 내용이 바뀌면 스크린 리더 사용자는 변화를 알아채지 못하기 때문입니다.

```html
<div aria-live="polite" id="status"></div>
<div aria-live="assertive" role="alert" id="error"></div>
```

| 값 | 동작 |
| --- | --- |
| `off` | 알리지 않습니다. 기본값입니다 |
| `polite` | 현재 읽고 있는 내용이 끝난 뒤 알립니다 |
| `assertive` | 읽던 내용을 중단하고 즉시 알립니다 |

`assertive` 는 사용자의 흐름을 끊으므로 오류처럼 즉시 알려야 하는 경우에만 사용합니다.

### 화면에서만 숨기는 방법

스크린 리더에는 읽히되 화면에는 보이지 않게 하려면 다음 CSS 를 사용합니다. `display: none` 이나 `visibility: hidden` 은 보조 기술도 읽지 않으므로 사용할 수 없습니다.

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

```html
<button>
  <svg aria-hidden="true">...</svg>
  <span class="sr-only">장바구니 열기</span>
</button>
```

## 접근성 점검 방법

1. **키보드만으로 조작해 봅니다.** 가장 빠르고 효과적인 점검 방법입니다.
2. **개발자 도구의 Lighthouse 를 실행합니다.** Chrome 의 Lighthouse 탭에서 Accessibility 항목을 검사하면 자동으로 찾을 수 있는 문제를 알려 줍니다.
3. **개발자 도구의 Accessibility 탭을 확인합니다.** 각 요소가 보조 기술에 어떤 이름과 역할로 전달되는지 볼 수 있습니다.
4. **스크린 리더로 직접 들어 봅니다.** Windows 에는 내레이터가 기본 탑재되어 있고(Ctrl + Windows + Enter), NVDA 는 무료로 사용할 수 있습니다.
5. **확대해서 확인합니다.** 브라우저에서 Ctrl 과 `+` 를 눌러 200% 로 키운 뒤 레이아웃이 무너지지 않는지 확인합니다.

자동 검사 도구가 찾아내는 문제는 전체의 일부입니다. `alt="이미지"` 처럼 형식은 갖췄지만 내용이 부적절한 경우는 사람이 직접 확인해야 합니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>접근성을 고려한 폼</title>
  <style>
    body { font-family: sans-serif; max-width: 560px; margin: 40px auto; padding: 0 20px; }
    .sr-only {
      position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
      overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0;
    }
    :focus-visible { outline: 3px solid #0066cc; outline-offset: 2px; }
    .field { margin-bottom: 16px; }
    label { display: block; margin-bottom: 4px; font-weight: bold; }
    input { width: 100%; padding: 8px; border: 1px solid #999; }
    .help { font-size: 14px; color: #555; margin-top: 4px; }
    .error { color: #c00; font-size: 14px; margin-top: 4px; }
    button { padding: 10px 20px; }
  </style>
</head>
<body>
  <h1>비밀번호 변경</h1>

  <form>
    <div class="field">
      <label for="current">현재 비밀번호</label>
      <input type="password" id="current" name="current" required
             autocomplete="current-password">
    </div>

    <div class="field">
      <label for="new-pw">새 비밀번호</label>
      <input type="password" id="new-pw" name="new-pw" required
             minlength="8" autocomplete="new-password"
             aria-describedby="pw-help pw-error"
             aria-invalid="false">
      <p class="help" id="pw-help">영문, 숫자, 특수문자를 포함해 8자 이상 입력하세요.</p>
      <p class="error" id="pw-error" role="alert"></p>
    </div>

    <button type="submit">변경하기</button>
  </form>

  <div aria-live="polite" class="sr-only" id="status"></div>

  <script>
    const form = document.querySelector('form');
    const pw = document.getElementById('new-pw');
    const err = document.getElementById('pw-error');
    const status = document.getElementById('status');

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      if (pw.value.length < 8) {
        pw.setAttribute('aria-invalid', 'true');
        err.textContent = '오류: 비밀번호는 8자 이상이어야 합니다.';
        pw.focus();
        return;
      }
      pw.setAttribute('aria-invalid', 'false');
      err.textContent = '';
      status.textContent = '비밀번호가 변경되었습니다.';
    });
  </script>
</body>
</html>
```

## 자주 하는 실수

1. **`outline: none` 으로 포커스 표시를 지웁니다.** 키보드 사용자가 현재 위치를 알 수 없게 됩니다.
2. **`<div>` 와 `<span>` 으로 버튼과 링크를 만듭니다.** 키보드 조작과 보조 기술 안내가 모두 사라집니다.
3. **`role` 만 붙이고 키보드 동작을 구현하지 않습니다.** `role="button"` 은 이름표일 뿐 기능을 만들지 않습니다.
4. **`aria-hidden="true"` 를 포커스를 받을 수 있는 요소에 붙입니다.** 스크린 리더에는 존재하지 않는데 Tab 으로는 도달하는 모순된 상태가 됩니다.
5. **`aria-expanded` 값을 갱신하지 않습니다.** 화면은 펼쳐졌는데 보조 기술은 접혀 있다고 안내합니다.
6. **화면에서만 숨기려고 `display: none` 을 씁니다.** 보조 기술도 읽지 않으므로 `.sr-only` 방식을 써야 합니다.
7. **`user-scalable=no` 로 확대를 막습니다.** 저시력 사용자가 내용을 읽을 수 없게 됩니다.
8. **`id` 를 문서 안에서 중복 사용합니다.** `aria-labelledby` 와 `label for` 가 엉뚱한 요소를 가리킵니다.

## 연습 과제

1. 자신이 만든 페이지를 마우스를 사용하지 않고 Tab 키만으로 처음부터 끝까지 이동해 보시기 바랍니다. 도달할 수 없는 기능이 있는지 확인합니다.
2. Chrome 의 Lighthouse 에서 Accessibility 검사를 실행하고, 지적된 항목을 하나씩 수정하시기 바랍니다.
3. `<div onclick>` 으로 만든 버튼과 `<button>` 을 나란히 두고, Tab 키와 Enter 키로 각각 눌러 보시기 바랍니다.
4. `.sr-only` 클래스를 만들어 아이콘 버튼에 숨겨진 이름을 붙이고, 개발자 도구의 Accessibility 탭에서 그 이름이 인식되는지 확인하시기 바랍니다.
5. Windows 내레이터(Ctrl + Windows + Enter)를 켜고 자신이 만든 페이지를 들어 보시기 바랍니다. 예상과 다르게 읽는 부분을 기록합니다.

## 관련 페이지

- [05. 폼(입력 양식)](05-HTML-Forms)
- [06. 시맨틱 구조](06-HTML-Semantic-Structure)
- [10. 선택자](10-CSS-Selectors)
