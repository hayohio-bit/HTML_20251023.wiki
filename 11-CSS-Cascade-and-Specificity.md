# 11. 우선순위와 상속

같은 요소에 서로 다른 규칙이 여러 개 적용될 때 브라우저는 어떤 값을 선택할까요. 이 판단 과정을 캐스케이드(cascade)라고 합니다. CSS 를 작성했는데 적용되지 않는 문제의 대부분은 이 규칙을 몰라서 발생합니다.

## 캐스케이드의 판단 순서

브라우저는 다음 순서로 값을 결정합니다. 앞 단계에서 승부가 나면 다음 단계로 넘어가지 않습니다.

1. **출처와 중요도**: 어디서 선언되었고 `!important` 가 붙었는지 확인합니다.
2. **명시도**: 선택자가 얼마나 구체적인지 계산합니다.
3. **선언 순서**: 나중에 선언된 규칙이 이깁니다.

### 1단계: 출처와 중요도

CSS 규칙은 세 곳에서 올 수 있습니다.

| 출처 | 설명 |
| --- | --- |
| 사용자 에이전트 | 브라우저의 기본 스타일 |
| 사용자 | 사용자가 브라우저에 직접 설정한 스타일 |
| 작성자 | 개발자가 작성한 스타일 |

우선순위는 다음과 같습니다. 위쪽이 약하고 아래쪽이 강합니다.

1. 사용자 에이전트의 일반 선언
2. 사용자의 일반 선언
3. **작성자의 일반 선언**
4. 작성자의 `!important` 선언
5. 사용자의 `!important` 선언
6. 사용자 에이전트의 `!important` 선언

`!important` 가 붙으면 순서가 뒤집힌다는 점이 특징입니다. 접근성을 위해 사용자가 설정한 스타일이 개발자의 강제 지정보다 우선하도록 설계된 규칙입니다.

### 2단계: 명시도

명시도(specificity)는 선택자가 얼마나 구체적으로 대상을 지목하는지를 나타내는 값입니다. 세 자리 숫자로 계산합니다.

| 자리 | 세는 대상 |
| --- | --- |
| 첫째 자리 | id 선택자의 개수 |
| 둘째 자리 | 클래스, 속성 선택자, 의사 클래스의 개수 |
| 셋째 자리 | 태그 선택자, 의사 요소의 개수 |

전체 선택자 `*` 와 결합자(`>`, `+`, `~`, 공백)는 명시도에 포함되지 않습니다.

계산 예시는 다음과 같습니다.

| 선택자 | 계산 | 명시도 |
| --- | --- | --- |
| `*` | 아무것도 없음 | 0, 0, 0 |
| `p` | 태그 1개 | 0, 0, 1 |
| `ul li` | 태그 2개 | 0, 0, 2 |
| `.card` | 클래스 1개 | 0, 1, 0 |
| `p.card` | 클래스 1개 + 태그 1개 | 0, 1, 1 |
| `input[type="text"]` | 속성 1개 + 태그 1개 | 0, 1, 1 |
| `li:hover` | 의사 클래스 1개 + 태그 1개 | 0, 1, 1 |
| `.card .title` | 클래스 2개 | 0, 2, 0 |
| `#header` | id 1개 | 1, 0, 0 |
| `#header .menu a` | id 1개 + 클래스 1개 + 태그 1개 | 1, 1, 1 |
| `style="..."` | 인라인 스타일 | 1, 0, 0, 0 |

비교는 첫째 자리부터 순서대로 합니다. 첫째 자리가 큰 쪽이 무조건 이기며, 같으면 둘째 자리를 비교합니다.

중요한 점은 **자릿수가 넘어가지 않는다**는 것입니다. 클래스를 11개 나열해도 id 선택자 하나를 이길 수 없습니다.

```css
.a.b.c.d.e.f.g.h.i.j.k { color: blue; }   /* 0, 11, 0 */
#x { color: red; }                         /* 1, 0, 0  → 이쪽이 적용됩니다 */
```

### 명시도 계산 연습

```css
/* 0, 0, 1 */
p { color: black; }

/* 0, 1, 1 */
p.intro { color: blue; }

/* 0, 1, 2 */
div p.intro { color: green; }

/* 0, 2, 1 */
.wrap p.intro { color: orange; }

/* 1, 0, 1 */
#main p { color: purple; }
```

위 다섯 규칙이 모두 하나의 요소에 적용될 수 있다면 명시도가 가장 높은 `#main p` 의 보라색이 적용됩니다.

### 특수한 경우

```css
/* :is() 와 :not() 은 괄호 안에서 가장 높은 명시도를 따릅니다 */
:is(h1, #title) { }      /* 1, 0, 0 */
p:not(.excluded) { }     /* 0, 1, 1 */

/* :where() 는 항상 0 으로 계산됩니다 */
:where(h1, #title) { }   /* 0, 0, 0 */
```

`:where()` 는 라이브러리나 기본 스타일을 만들 때 유용합니다. 명시도가 0 이므로 사용자가 어떤 선택자로든 쉽게 덮어쓸 수 있습니다.

### 3단계: 선언 순서

출처와 명시도가 모두 같다면 **나중에 선언된 규칙**이 적용됩니다.

```css
p { color: red; }
p { color: blue; }   /* 이쪽이 적용됩니다 */
```

이 규칙 때문에 CSS 파일을 연결하는 순서가 중요합니다.

```html
<link rel="stylesheet" href="reset.css">
<link rel="stylesheet" href="common.css">
<link rel="stylesheet" href="page.css">   <!-- 가장 강합니다 -->
```

## `!important`

선언 뒤에 `!important` 를 붙이면 명시도 계산을 건너뛰고 우선 적용됩니다.

```css
p { color: red !important; }
#main p { color: blue; }   /* 명시도가 높아도 빨간색이 적용됩니다 */
```

`!important` 끼리 충돌하면 그때는 다시 명시도와 선언 순서로 비교합니다.

### `!important` 를 피해야 하는 이유

`!important` 를 쓰면 그 값을 덮어쓰기 위해 다시 `!important` 를 써야 하고, 결국 프로젝트 전체가 `!important` 로 채워집니다. 어떤 값이 적용될지 예측할 수 없게 되어 유지 보수가 어려워집니다.

CSS 가 적용되지 않을 때 `!important` 를 붙이기 전에 다음을 확인하시기 바랍니다.

1. 선택자가 실제로 그 요소를 가리키고 있는지 개발자 도구에서 확인합니다.
2. 다른 규칙의 명시도가 더 높지 않은지 확인합니다.
3. 선언 순서가 뒤에 있는지 확인합니다.
4. 속성 이름과 값의 철자가 맞는지 확인합니다.
5. 부모 요소가 화면에 표시되고 있는지 확인합니다.

`!important` 가 정당한 경우도 있습니다. 수정할 수 없는 외부 라이브러리의 인라인 스타일을 덮어써야 할 때, 또는 유틸리티 클래스처럼 항상 이겨야 하는 규칙을 만들 때입니다.

## 상속

일부 CSS 속성은 부모에 지정하면 자식에게 자동으로 전달됩니다. 이를 상속(inheritance)이라고 합니다.

```html
<div class="parent">
  부모의 글자
  <p>자식의 글자도 같은 색과 글꼴로 표시됩니다.</p>
</div>
```

```css
.parent {
  color: #06c;
  font-family: "Noto Sans KR", sans-serif;
  font-size: 18px;
  line-height: 1.8;
}
```

### 상속되는 속성

주로 텍스트와 관련된 속성이 상속됩니다.

| 분류 | 속성 |
| --- | --- |
| 글자 | `color`, `font-family`, `font-size`, `font-weight`, `font-style` |
| 문단 | `line-height`, `text-align`, `text-indent`, `letter-spacing`, `word-spacing`, `white-space` |
| 목록 | `list-style`, `list-style-type`, `list-style-position` |
| 표 | `border-collapse`, `border-spacing`, `caption-side` |
| 기타 | `visibility`, `cursor`, `direction` |

### 상속되지 않는 속성

박스의 형태와 위치에 관한 속성은 상속되지 않습니다. 부모의 여백이 자식에게 그대로 전달되면 화면이 무너지기 때문입니다.

`width`, `height`, `margin`, `padding`, `border`, `background`, `display`, `position`, `float`, `overflow`, `z-index` 등이 여기에 해당합니다.

배경색이 자식에게 전달되는 것처럼 보이는 이유는 상속이 아니라 배경이 투명해서 부모의 배경이 비쳐 보이기 때문입니다. `background-color` 의 기본값은 `transparent` 입니다.

### 상속을 제어하는 키워드

모든 CSS 속성에 다음 네 가지 값을 지정할 수 있습니다.

| 키워드 | 동작 |
| --- | --- |
| `inherit` | 부모의 계산된 값을 그대로 물려받습니다 |
| `initial` | CSS 규격에 정의된 초기값으로 되돌립니다 |
| `unset` | 상속되는 속성이면 `inherit`, 아니면 `initial` 처럼 동작합니다 |
| `revert` | 브라우저 기본 스타일로 되돌립니다 |

```css
/* 링크가 주변 글자 색을 따르게 합니다 */
a { color: inherit; }

/* 상속되지 않는 속성을 강제로 물려받게 합니다 */
.child { border: inherit; }

/* 특정 요소만 기본 상태로 되돌립니다 */
.reset-me { all: unset; }
```

`all` 은 모든 속성을 한꺼번에 지정하는 특수한 속성입니다. `all: unset` 은 그 요소의 모든 스타일을 없애므로 사용자 정의 컴포넌트를 만들 때 쓰입니다.

## 왜 내 CSS 가 적용되지 않을까

실제로 자주 마주치는 원인을 순서대로 정리합니다.

### 1. 선택자가 대상을 가리키지 않는 경우

개발자 도구의 Elements 탭에서 요소를 클릭하면 오른쪽 Styles 패널에 적용된 규칙이 표시됩니다. 작성한 규칙이 목록에 아예 없다면 선택자가 잘못된 것입니다.

```css
/* 클래스 이름의 마침표를 빠뜨렸습니다 */
card { color: red; }     /* card 라는 태그를 찾습니다 */
.card { color: red; }    /* 올바른 표기입니다 */
```

### 2. 다른 규칙에 덮인 경우

Styles 패널에서 취소선이 그어진 선언은 다른 규칙에 덮인 것입니다. 그 아래 또는 위에 표시된 규칙을 확인하면 무엇이 이겼는지 알 수 있습니다.

### 3. 문법 오류로 무시된 경우

CSS 는 이해할 수 없는 선언을 조용히 건너뜁니다. 세미콜론 누락, 단위 누락, 철자 오류가 흔한 원인입니다.

```css
.box {
  width: 100          /* 단위가 없어 무효입니다 */
  height: 50px;       /* 앞 줄의 세미콜론이 없어 이 줄까지 무시됩니다 */
  colour: red;        /* 철자가 틀려 무시됩니다 */
}
```

### 4. 상속되지 않는 속성인 경우

부모에 `border` 를 지정했는데 자식에 나타나지 않는다면 상속되지 않는 속성이기 때문입니다.

### 5. 해당 요소에 적용할 수 없는 속성인 경우

인라인 요소에는 `width`, `height`, 상하 `margin` 이 적용되지 않습니다. 자세한 내용은 [16. display 와 요소의 흐름](16-CSS-Display-and-Flow) 에서 다룹니다.

### 6. 캐시 때문인 경우

CSS 파일을 수정했는데 반영되지 않는다면 브라우저가 이전 파일을 캐시에서 불러오고 있을 수 있습니다. Ctrl 과 Shift 를 누른 채 R 을 눌러 강제 새로 고침하시기 바랍니다.

## 캐스케이드 레이어

`@layer` 는 우선순위 그룹을 직접 만드는 최신 기능입니다. 레이어에 속한 규칙은 명시도와 관계없이 레이어 순서로 먼저 비교됩니다.

```css
@layer reset, base, components, utilities;

@layer reset {
  * { margin: 0; }
}

@layer components {
  #special-card { padding: 20px; }   /* 명시도 1, 0, 0 */
}

@layer utilities {
  .p-0 { padding: 0; }               /* 명시도 0, 1, 0 이지만 이쪽이 적용됩니다 */
}
```

레이어 선언 순서에서 나중에 온 레이어가 이깁니다. 위 예시에서는 `utilities` 가 `components` 보다 뒤에 선언되었으므로, 명시도가 낮은 `.p-0` 이 `#special-card` 를 덮어씁니다.

레이어에 속하지 않은 규칙은 모든 레이어보다 강합니다. 주요 브라우저의 최신 버전에서 지원됩니다.

## 종합 예시

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>우선순위 실습</title>
  <style>
    body { font-family: sans-serif; max-width: 640px; margin: 40px auto; padding: 0 20px; }
    .demo { border: 1px solid #ddd; padding: 12px; margin-bottom: 8px; }

    /* 명시도 0, 0, 1 */
    p { color: black; }

    /* 명시도 0, 1, 0 */
    .text { color: blue; }

    /* 명시도 0, 1, 1 */
    p.text { color: green; }

    /* 명시도 0, 2, 1 */
    .demo p.text { color: orange; }

    /* 명시도 1, 0, 1 */
    #special p { color: purple; }

    /* 상속 실험 */
    .parent {
      color: #c0392b;
      font-style: italic;
      border: 2px dashed #c0392b;   /* border 는 상속되지 않습니다 */
      padding: 12px;
    }

    /* 상속 강제 */
    .parent .inherit-border { border: inherit; }

    /* 링크가 주변 색을 따르게 합니다 */
    .parent a { color: inherit; }
  </style>
</head>
<body>
  <h1>명시도 비교</h1>

  <div class="demo">
    <p class="text">이 문장은 주황색으로 표시됩니다. (.demo p.text 가 이깁니다)</p>
  </div>

  <div class="demo" id="special">
    <p class="text">이 문장은 보라색으로 표시됩니다. (#special p 가 이깁니다)</p>
  </div>

  <div class="demo">
    <p class="text" style="color: #e67e22;">
      인라인 스타일이 있으므로 이 색이 적용됩니다.
    </p>
  </div>

  <h1>상속</h1>

  <div class="parent">
    부모의 글자입니다. 색과 기울임이 지정되어 있습니다.
    <p>자식 문단입니다. 색과 기울임은 물려받지만 테두리는 물려받지 않습니다.</p>
    <p class="inherit-border">이 문단은 border: inherit 로 테두리를 물려받았습니다.</p>
    <p><a href="#">이 링크는 부모의 색을 따릅니다.</a></p>
  </div>
</body>
</html>
```

## 자주 하는 실수

1. **`!important` 로 문제를 덮습니다.** 원인을 찾지 않고 강제로 적용하면 나중에 더 큰 문제가 됩니다.
2. **선택자를 불필요하게 길게 씁니다.** `body #wrap .list li a` 처럼 쓰면 명시도가 높아져 나중에 수정할 수 없게 됩니다.
3. **`id` 로 스타일을 지정합니다.** 명시도가 지나치게 높아 재사용과 수정이 어렵습니다.
4. **명시도가 같은데 순서를 확인하지 않습니다.** 나중에 선언된 쪽이 이깁니다.
5. **상속되지 않는 속성을 기대합니다.** `background`, `border`, `padding` 은 자식에게 전달되지 않습니다.
6. **CSS 파일의 연결 순서를 고려하지 않습니다.** 공통 스타일을 나중에 연결하면 페이지 전용 스타일을 덮어씁니다.
7. **자릿수가 넘어간다고 착각합니다.** 클래스 열 개를 써도 id 하나를 이길 수 없습니다.

## 연습 과제

1. 같은 문단에 다섯 가지 서로 다른 명시도의 규칙을 지정하고, 실제로 어떤 색이 적용되는지 예측한 뒤 확인하시기 바랍니다.
2. 개발자 도구의 Styles 패널에서 취소선이 그어진 선언을 찾아보고, 무엇이 그 선언을 덮었는지 확인하시기 바랍니다.
3. 부모에 `color`, `border`, `padding` 을 지정하고 자식에게 무엇이 전달되는지 확인하시기 바랍니다.
4. `a { color: inherit; }` 를 적용한 경우와 적용하지 않은 경우의 링크 색을 비교하시기 바랍니다.
5. `!important` 를 붙인 규칙과 인라인 스타일을 함께 지정해 어느 쪽이 이기는지 확인하시기 바랍니다.
6. `:where()` 로 감싼 선택자와 그렇지 않은 선택자의 명시도 차이를 실험하시기 바랍니다.

## 관련 페이지

- [09. CSS 적용 방법과 기본 문법](09-CSS-Basics)
- [10. 선택자](10-CSS-Selectors)
- [12. 단위와 색상](12-CSS-Units-and-Colors)
