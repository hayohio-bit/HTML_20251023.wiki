# 24. Sass(SCSS) 입문

Sass 는 CSS 전처리기(preprocessor)입니다. 전처리기란 자체 문법으로 작성한 파일을 브라우저가 이해할 수 있는 일반 CSS 로 변환해 주는 도구를 말합니다. 변수, 중첩, 함수, 파일 분할 같은 기능을 제공해 대규모 스타일 시트를 관리하기 쉽게 만듭니다.

> 이 페이지의 문법과 지원 상태는 Sass 공식 문서(sass-lang.com)를 조회해 확인한 내용을 기준으로 작성했습니다.

## SCSS 와 SASS 문법

Sass 는 두 가지 문법을 제공합니다.

**SCSS** 는 `.scss` 확장자를 사용하며 CSS 와 문법이 거의 같습니다. 중괄호와 세미콜론을 그대로 씁니다. 기존 CSS 파일의 확장자만 바꾸면 그대로 유효한 SCSS 가 되므로 배우기 쉽습니다.

```scss
.card {
  padding: 16px;
  .title { font-size: 20px; }
}
```

**들여쓰기 문법**은 `.sass` 확장자를 사용하며 중괄호와 세미콜론 대신 들여쓰기로 구조를 나타냅니다.

```sass
.card
  padding: 16px
  .title
    font-size: 20px
```

현재는 SCSS 가 압도적으로 널리 쓰입니다. 이 페이지에서도 SCSS 를 기준으로 설명합니다.

## 설치와 컴파일

Sass 파일은 브라우저가 직접 읽지 못하므로 CSS 로 변환해야 합니다.

```bash
# Node.js 환경에서 설치
npm install -g sass

# 한 번 변환
sass input.scss output.css

# 파일이 바뀔 때마다 자동으로 변환
sass --watch scss/style.scss:css/style.css

# 폴더 단위로 감시
sass --watch scss:css

# 압축된 형태로 출력
sass --style=compressed scss/style.scss:css/style.min.css

# 소스맵 없이 출력
sass --no-source-map scss/style.scss:css/style.css
```

Visual Studio Code 를 사용한다면 Live Sass Compiler 확장으로 설치 없이 자동 변환할 수도 있습니다.

컴파일 결과인 `.css` 파일을 직접 수정하면 안 됩니다. 다음 컴파일에서 덮어써지기 때문입니다. 항상 `.scss` 를 수정하고 다시 변환하시기 바랍니다.

## 변수

```scss
$brand-color: #1a4f8a;
$font-body: "Noto Sans KR", sans-serif;
$space-md: 16px;
$radius: 8px;

.btn {
  background: $brand-color;
  font-family: $font-body;
  padding: $space-md;
  border-radius: $radius;
}
```

### Sass 변수와 CSS 변수의 차이

| 항목 | Sass 변수(`$`) | CSS 변수(`--`) |
| --- | --- | --- |
| 처리 시점 | 컴파일할 때 값이 확정됩니다 | 브라우저가 실행할 때 계산됩니다 |
| 결과 파일 | 값으로 치환되어 사라집니다 | 그대로 남습니다 |
| 실행 중 변경 | 불가능합니다 | JavaScript 로 가능합니다 |
| 상속 | 없습니다. 범위 규칙을 따릅니다 | 부모에서 자식으로 상속됩니다 |
| 미디어 쿼리 조건 | 사용할 수 있습니다 | 사용할 수 없습니다 |

두 가지를 함께 쓰는 방식이 실용적입니다. 컴파일 시점에 결정되는 값(브레이크포인트, 계산에 쓰이는 상수)은 Sass 변수로, 실행 중에 바뀔 수 있는 값(테마 색상)은 CSS 변수로 두시기 바랍니다.

```scss
$breakpoint-md: 768px;   // 미디어 쿼리에 써야 하므로 Sass 변수

:root {
  --brand: #{$brand-color};   // 실행 중에 바뀔 수 있으므로 CSS 변수로 내보냅니다
}

@media (min-width: $breakpoint-md) {
  .container { max-width: 720px; }
}
```

`#{...}` 는 보간(interpolation)이라고 하며, Sass 값을 문자열 안에 끼워 넣는 문법입니다.

### `!default`

이미 값이 정의되어 있으면 그 값을 유지하고, 없을 때만 지정합니다. 라이브러리에서 기본값을 제공하면서 사용자가 덮어쓸 수 있게 할 때 사용합니다.

```scss
$border-radius: 4px !default;
```

## 중첩

선택자를 계층 구조로 작성합니다.

```scss
.card {
  padding: 20px;
  border-radius: 12px;

  .title {
    font-size: 20px;
    margin-bottom: 8px;
  }

  .body {
    color: #6b7280;
  }
}
```

컴파일 결과는 다음과 같습니다.

```css
.card { padding: 20px; border-radius: 12px; }
.card .title { font-size: 20px; margin-bottom: 8px; }
.card .body { color: #6b7280; }
```

### `&` 부모 참조

`&` 는 바깥 선택자로 치환됩니다.

```scss
.btn {
  background: #1a4f8a;

  &:hover { background: #0d3766; }
  &:disabled { opacity: 0.5; }
  &.active { border-color: #f59e0b; }
  & + & { margin-left: 8px; }        /* .btn + .btn */

  .dark-mode & { background: #60a5fa; }   /* .dark-mode .btn */
}
```

`&` 를 문자열과 결합해 BEM 형식의 클래스를 만들 수 있습니다.

```scss
.card {
  &__title { font-size: 20px; }      /* .card__title */
  &__body  { color: #6b7280; }       /* .card__body */
  &--featured { border-color: #f59e0b; }   /* .card--featured */
}
```

이 방식은 편리하지만 단점도 있습니다. 파일에서 `.card__title` 을 검색해도 찾을 수 없어 코드를 추적하기 어려워집니다. 팀 안에서 방침을 정해 두는 편이 좋습니다.

### 중첩의 깊이

중첩을 깊게 하면 다음 문제가 생깁니다.

```scss
/* 권장하지 않는 방식 */
.page {
  .content {
    .article {
      .title {
        a { color: blue; }
      }
    }
  }
}
/* 결과: .page .content .article .title a — 명시도가 높아 덮어쓰기 어렵습니다 */
```

**세 단계를 넘지 않는 편이 좋습니다.** 필요하면 중간 단계에서 클래스를 새로 만들어 중첩을 끊으시기 바랍니다.

### 속성 중첩

같은 접두사를 가진 속성을 묶을 수 있습니다.

```scss
.box {
  font: {
    family: sans-serif;
    size: 16px;
    weight: 700;
  }
  margin: auto {
    bottom: 20px;
  }
}
```

읽기 어려워질 수 있어 자주 쓰이지는 않습니다.

## 파일 분할과 모듈

### 파셜

파일 이름을 밑줄로 시작하면 파셜(partial)이 됩니다. 파셜은 독립된 CSS 파일로 컴파일되지 않고 다른 파일에서 불러와 쓰입니다.

```
scss/
├── _variables.scss
├── _mixins.scss
├── _reset.scss
├── _buttons.scss
├── _card.scss
└── style.scss        ← 이 파일만 style.css 로 컴파일됩니다
```

### `@use` (현재 권장)

다른 파일을 모듈로 불러옵니다.

```scss
// _variables.scss
$brand: #1a4f8a;
$space: 16px;
```

```scss
// style.scss
@use "variables";

.btn {
  background: variables.$brand;
  padding: variables.$space;
}
```

기본적으로 파일 이름이 이름공간(namespace)이 됩니다. `as` 로 바꾸거나 없앨 수 있습니다.

```scss
@use "variables" as v;
.btn { background: v.$brand; }

@use "variables" as *;      // 이름공간 없이 사용합니다
.btn { background: $brand; }
```

`as *` 는 편리하지만 어느 파일에서 온 값인지 알 수 없고 이름이 충돌할 수 있으므로 신중히 사용하시기 바랍니다.

같은 파일을 여러 곳에서 `@use` 해도 실제로는 **한 번만 로드됩니다.** 중복 출력이 발생하지 않습니다.

### `with` 로 설정값 전달

`!default` 로 선언된 변수를 불러올 때 덮어쓸 수 있습니다.

```scss
// _library.scss
$black: #000 !default;
$border-radius: 0.25rem !default;

code {
  border-radius: $border-radius;
}
```

```scss
// style.scss
@use "library" with ($black: #333, $border-radius: 0.5rem);
```

### `@forward`

불러온 모듈의 내용을 다시 밖으로 내보냅니다. 여러 파셜을 하나의 진입점으로 묶을 때 사용합니다.

```scss
// _index.scss
@forward "variables";
@forward "mixins";
@forward "functions";
```

```scss
// style.scss
@use "index" as *;   // 세 파일의 내용을 한 번에 사용할 수 있습니다
```

`as` 로 접두사를 붙여 이름 충돌을 피할 수 있습니다.

```scss
// _index.scss
@forward "list" as list-*;   // reset 이라는 mixin 이 list-reset 으로 노출됩니다
```

`show` 와 `hide` 로 내보낼 항목을 고를 수 있습니다.

```scss
@forward "library" show $black, border-radius;
@forward "library" hide $internal-value;
```

### `@import` 는 폐기 예정입니다

과거에는 `@import` 로 파일을 불러왔습니다.

```scss
@import "variables";   // 폐기 예정 문법입니다
```

**Dart Sass 1.80.0 부터 `@import` 는 폐기 예정(deprecated) 상태이며, Dart Sass 3.0.0 에서 언어에서 제거될 예정입니다.** 공식 문서에 따르면 Dart Sass 3.0.0 은 1.80.0 이 나온 시점으로부터 최소 2년 이후에 출시될 계획입니다. 전역 내장 함수 호출도 함께 폐기 예정으로 표시되어 경고를 출력합니다.

`@import` 의 문제는 다음과 같습니다. 모든 변수와 믹스인이 전역에 노출되어 이름이 충돌합니다. 같은 파일을 여러 번 불러오면 CSS 가 중복 출력됩니다. 어떤 값이 어느 파일에서 왔는지 추적하기 어렵습니다.

새로 작성하는 코드에서는 `@use` 와 `@forward` 를 사용하시기 바랍니다. 기존 프로젝트는 공식 마이그레이션 도구로 자동 변환할 수 있습니다.

```bash
sass-migrator --migrate-deps module style.scss
```

## 믹스인

반복되는 스타일 묶음을 정의하고 재사용합니다.

```scss
@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  @include flex-center;
  height: 100vh;
}
```

### 인자를 받는 믹스인

```scss
@mixin button-variant($bg, $color: #fff, $padding: 10px 20px) {
  background: $bg;
  color: $color;
  padding: $padding;
  border: none;
  border-radius: 6px;

  &:hover {
    background: darken($bg, 10%);
  }
}

.btn-primary { @include button-variant(#1a4f8a); }
.btn-danger  { @include button-variant(#dc2626, #fff, 12px 24px); }

/* 이름을 지정해 전달할 수 있습니다 */
.btn-ghost { @include button-variant($bg: transparent, $color: #1a4f8a); }
```

### 가변 인자

```scss
@mixin shadow($shadows...) {
  box-shadow: $shadows;
}

.card {
  @include shadow(0 1px 2px rgba(0,0,0,0.06), 0 4px 12px rgba(0,0,0,0.1));
}
```

### `@content` 로 블록 전달

미디어 쿼리를 다루는 데 특히 유용합니다.

```scss
$bp-md: 768px;
$bp-lg: 1024px;

@mixin respond($breakpoint) {
  @if $breakpoint == md {
    @media (min-width: $bp-md) { @content; }
  } @else if $breakpoint == lg {
    @media (min-width: $bp-lg) { @content; }
  } @else {
    @warn "알 수 없는 브레이크포인트: #{$breakpoint}";
  }
}

.container {
  padding: 16px;

  @include respond(md) {
    padding: 24px;
    max-width: 720px;
  }

  @include respond(lg) {
    padding: 32px;
    max-width: 1140px;
  }
}
```

브레이크포인트 값을 한 곳에서 관리할 수 있고, 각 컴포넌트의 반응형 규칙을 그 컴포넌트 정의 안에 함께 둘 수 있습니다.

## `@extend`

다른 선택자의 스타일을 물려받습니다.

```scss
%message-base {
  padding: 12px 16px;
  border-radius: 8px;
  border-left: 4px solid;
}

.message-success {
  @extend %message-base;
  border-color: #22c55e;
  background: #f0fdf4;
}

.message-error {
  @extend %message-base;
  border-color: #dc2626;
  background: #fef2f2;
}
```

`%` 로 시작하는 선택자를 플레이스홀더(placeholder)라고 합니다. 그 자체로는 CSS 에 출력되지 않고 `@extend` 로 불러올 때만 사용됩니다.

컴파일 결과는 다음과 같습니다.

```css
.message-success, .message-error {
  padding: 12px 16px;
  border-radius: 8px;
  border-left: 4px solid;
}
.message-success { border-color: #22c55e; background: #f0fdf4; }
.message-error { border-color: #dc2626; background: #fef2f2; }
```

### `@extend` 와 `@mixin` 의 선택

| 항목 | `@extend` | `@mixin` |
| --- | --- | --- |
| 출력 | 선택자를 묶어 한 번만 출력합니다 | 사용할 때마다 복사됩니다 |
| 인자 | 받을 수 없습니다 | 받을 수 있습니다 |
| 파일 크기 | 작습니다 | 커집니다(압축하면 차이가 줄어듭니다) |
| 예측 가능성 | 선택자 순서가 바뀔 수 있습니다 | 그 자리에 그대로 출력됩니다 |

`@extend` 는 미디어 쿼리 경계를 넘을 수 없고, 선택자 목록이 예상하지 못한 곳에 합쳐지는 문제가 있습니다. **실무에서는 `@mixin` 을 쓰는 편이 안전하다는 의견이 우세합니다.**

## 내장 모듈과 함수

Sass 는 기능별 내장 모듈을 제공합니다. `@use` 로 불러와 사용합니다.

```scss
@use "sass:math";
@use "sass:color";
@use "sass:string";
@use "sass:list";
@use "sass:map";
```

### `sass:math`

```scss
@use "sass:math";

.col {
  width: math.div(100%, 3);      // 나눗셈
  padding: math.round(15.6px);   // 반올림
}

$max: math.max(10px, 20px);
$abs: math.abs(-5);
$ceil: math.ceil(4.2);
$floor: math.floor(4.8);
```

나눗셈에 `/` 를 쓰는 방식은 폐기 예정입니다. `math.div()` 를 사용하시기 바랍니다.

### `sass:color`

```scss
@use "sass:color";

$brand: #1a4f8a;

.btn {
  background: $brand;
  &:hover { background: color.adjust($brand, $lightness: -10%); }
  border-color: color.adjust($brand, $lightness: 20%);
}

.overlay { background: color.change($brand, $alpha: 0.6); }
```

`darken()`, `lighten()`, `rgba()` 같은 전역 함수도 여전히 동작하지만, 앞서 확인한 대로 전역 내장 함수는 폐기 예정으로 표시되어 있습니다. 모듈 형태로 부르는 편이 안전합니다.

### `sass:map`

키와 값의 쌍을 다룹니다. 디자인 토큰을 정리할 때 유용합니다.

```scss
@use "sass:map";

$colors: (
  "primary": #1a4f8a,
  "danger":  #dc2626,
  "success": #22c55e,
);

@each $name, $color in $colors {
  .text-#{$name} { color: $color; }
  .bg-#{$name}   { background: $color; }
}

.btn { background: map.get($colors, "primary"); }
```

## 제어 구문

### `@if`, `@else`

```scss
@mixin theme($mode) {
  @if $mode == dark {
    background: #111827;
    color: #e5e7eb;
  } @else if $mode == light {
    background: #ffffff;
    color: #1f2937;
  } @else {
    @error "지원하지 않는 모드입니다: #{$mode}";
  }
}
```

### `@for`

```scss
@for $i from 1 through 5 {
  .mt-#{$i} { margin-top: $i * 4px; }
}
/* .mt-1 { margin-top: 4px; } ... .mt-5 { margin-top: 20px; } */

/* through 는 끝값을 포함하고, to 는 포함하지 않습니다 */
@for $i from 1 to 5 { }   /* 1, 2, 3, 4 */
```

### `@each`

```scss
$sizes: (sm: 12px, md: 16px, lg: 20px);

@each $name, $size in $sizes {
  .text-#{$name} { font-size: $size; }
}

$icons: home, search, user;
@each $icon in $icons {
  .icon-#{$icon} { background-image: url("/icons/#{$icon}.svg"); }
}
```

### `@while`

```scss
$i: 1;
@while $i <= 3 {
  .col-#{$i} { width: math.div(100%, 3) * $i; }
  $i: $i + 1;
}
```

`@for` 나 `@each` 로 표현할 수 있는 경우가 대부분이라 잘 쓰이지 않습니다.

## 함수 정의

```scss
@use "sass:math";

@function rem($px, $base: 16px) {
  @return math.div($px, $base) * 1rem;
}

.title {
  font-size: rem(24px);   /* 1.5rem */
  margin-bottom: rem(32px);
}
```

믹스인은 여러 선언을 출력하고 함수는 값 하나를 반환한다는 점이 다릅니다.

## 프로젝트 구조 예시

```
scss/
├── abstracts/
│   ├── _variables.scss
│   ├── _mixins.scss
│   ├── _functions.scss
│   └── _index.scss        ← @forward 로 위 세 개를 묶습니다
├── base/
│   ├── _reset.scss
│   ├── _typography.scss
│   └── _index.scss
├── components/
│   ├── _button.scss
│   ├── _card.scss
│   ├── _form.scss
│   └── _index.scss
├── layout/
│   ├── _header.scss
│   ├── _footer.scss
│   ├── _grid.scss
│   └── _index.scss
├── pages/
│   └── _home.scss
└── style.scss
```

```scss
// abstracts/_index.scss
@forward "variables";
@forward "mixins";
@forward "functions";
```

```scss
// components/_button.scss
@use "../abstracts" as *;

.btn {
  padding: $space-2 $space-4;
  background: $brand;
  border-radius: $radius;

  @include respond(md) {
    padding: $space-3 $space-5;
  }
}
```

```scss
// style.scss
@use "base";
@use "layout";
@use "components";
@use "pages/home";
```

각 컴포넌트 파일이 필요한 변수와 믹스인을 직접 `@use` 로 불러오는 구조입니다. 어떤 값을 쓰는지 파일 상단만 보면 알 수 있습니다.

## 종합 예시

```scss
// ===== _abstracts.scss =====
@use "sass:math";
@use "sass:color";

// 색상
$brand:   #1a4f8a !default;
$danger:  #dc2626 !default;
$success: #22c55e !default;
$text:    #1f2937 !default;
$muted:   #6b7280 !default;
$border:  #e5e7eb !default;

$colors: (
  "primary": $brand,
  "danger":  $danger,
  "success": $success,
);

// 간격
$space-1: 4px;
$space-2: 8px;
$space-3: 16px;
$space-4: 24px;
$space-5: 32px;

// 브레이크포인트
$bp-sm: 480px;
$bp-md: 768px;
$bp-lg: 1024px;

$radius: 8px;

// 함수
@function rem($px, $base: 16px) {
  @return math.div($px, $base) * 1rem;
}

// 믹스인
@mixin respond($bp) {
  @if $bp == sm      { @media (min-width: $bp-sm) { @content; } }
  @else if $bp == md { @media (min-width: $bp-md) { @content; } }
  @else if $bp == lg { @media (min-width: $bp-lg) { @content; } }
  @else { @warn "알 수 없는 브레이크포인트: #{$bp}"; }
}

@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin ellipsis($lines: 1) {
  @if $lines == 1 {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
  } @else {
    display: -webkit-box;
    -webkit-line-clamp: $lines;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
}

@mixin button-variant($bg, $fg: #fff) {
  background: $bg;
  color: $fg;
  &:hover:not(:disabled) { background: color.adjust($bg, $lightness: -8%); }
  &:disabled { opacity: 0.5; cursor: not-allowed; }
}


// ===== _button.scss =====
@use "abstracts" as *;

.btn {
  display: inline-flex;
  align-items: center;
  gap: $space-2;
  padding: $space-2 $space-4;
  border: none;
  border-radius: $radius;
  font-size: rem(15px);
  cursor: pointer;
  transition: background-color 0.2s;

  @include button-variant($brand);

  &--danger  { @include button-variant($danger); }
  &--success { @include button-variant($success); }
  &--ghost {
    background: transparent;
    color: $brand;
    border: 1px solid $brand;
    &:hover:not(:disabled) { background: rgba($brand, 0.08); }
  }

  &--block { width: 100%; justify-content: center; }

  & + & { margin-left: $space-2; }
}


// ===== _card.scss =====
@use "abstracts" as *;

.card {
  border: 1px solid $border;
  border-radius: $radius * 1.5;
  padding: $space-4;
  background: #fff;

  &__title {
    margin: 0 0 $space-2;
    font-size: rem(20px);
    @include ellipsis(1);
  }

  &__body {
    margin: 0;
    color: $muted;
    @include ellipsis(3);
  }

  &__footer {
    margin-top: $space-3;
    padding-top: $space-3;
    border-top: 1px solid $border;
    @include flex-center;
    justify-content: space-between;
  }

  &--featured { border-color: $brand; border-width: 2px; }

  @include respond(md) {
    padding: $space-5;
  }
}


// ===== _utilities.scss =====
@use "abstracts" as *;

// 색상 유틸리티 자동 생성
@each $name, $color in $colors {
  .text-#{$name} { color: $color; }
  .bg-#{$name}   { background-color: $color; }
  .border-#{$name} { border-color: $color; }
}

// 간격 유틸리티 자동 생성
@for $i from 0 through 5 {
  .m-#{$i}  { margin: $i * 8px; }
  .mt-#{$i} { margin-top: $i * 8px; }
  .mb-#{$i} { margin-bottom: $i * 8px; }
  .p-#{$i}  { padding: $i * 8px; }
}


// ===== style.scss =====
@use "button";
@use "card";
@use "utilities";
```

## 자주 하는 실수

1. **컴파일된 `.css` 파일을 직접 수정합니다.** 다음 컴파일에서 사라집니다.
2. **`@import` 를 계속 사용합니다.** Dart Sass 1.80.0 부터 폐기 예정이며 3.0.0 에서 제거됩니다.
3. **중첩을 깊게 합니다.** 명시도가 높아지고 컴파일 결과를 예측하기 어려워집니다. 세 단계를 넘지 않는 편이 좋습니다.
4. **`&__title` 방식을 남용해 검색이 불가능해집니다.** 팀 방침을 정해 두시기 바랍니다.
5. **`@extend` 를 미디어 쿼리 안에서 쓰려고 합니다.** 경계를 넘을 수 없어 오류가 발생합니다.
6. **나눗셈에 `/` 를 씁니다.** `math.div()` 를 사용하시기 바랍니다.
7. **Sass 변수로 테마를 만들려 합니다.** 컴파일 시점에 값이 확정되므로 실행 중에 바꿀 수 없습니다. 테마에는 CSS 변수를 쓰시기 바랍니다.
8. **모든 것을 믹스인으로 만듭니다.** 인자가 없고 재사용도 적다면 클래스 하나로 충분한 경우가 많습니다.
9. **`.map` 파일을 배포에 포함시킵니다.** 소스맵은 개발용이므로 배포할 때는 `--no-source-map` 을 지정하거나 별도로 처리하시기 바랍니다.

## Sass 를 꼭 써야 하는가

최근 CSS 는 Sass 의 주요 기능을 상당 부분 흡수했습니다.

| 기능 | Sass | 표준 CSS |
| --- | --- | --- |
| 변수 | `$변수` | 사용자 정의 속성(`--변수`) |
| 중첩 | 지원 | 지원(최근 추가) |
| 파일 분할 | `@use`, `@forward` | `@import`(성능 부담이 있습니다) |
| 믹스인 | `@mixin`, `@include` | 없습니다 |
| 반복문 | `@for`, `@each` | 없습니다 |
| 조건문 | `@if` | 없습니다 |
| 색 조작 함수 | `color.adjust()` 등 | `color-mix()` 등 일부 |
| 컴파일 필요 | 필요합니다 | 필요 없습니다 |

작은 프로젝트라면 CSS 변수와 중첩만으로도 충분한 경우가 많습니다. Sass 가 여전히 유리한 지점은 믹스인, 반복문, 그리고 `@use` 를 통한 체계적인 파일 관리입니다. 유틸리티 클래스를 수십 개 자동 생성하거나 브레이크포인트 믹스인을 반복해서 쓰는 상황이라면 Sass 의 이점이 분명합니다.

## 연습 과제

1. Sass 를 설치하고 `--watch` 옵션으로 자동 컴파일을 설정하시기 바랍니다. `.scss` 를 수정했을 때 `.css` 가 즉시 바뀌는지 확인합니다.
2. 색상과 간격을 변수로 정의한 `_variables.scss` 를 만들고 `@use` 로 불러와 사용하시기 바랍니다.
3. 브레이크포인트 믹스인을 만들고 `@content` 로 미디어 쿼리 블록을 전달하시기 바랍니다.
4. `@each` 로 색상 유틸리티 클래스를, `@for` 로 간격 유틸리티 클래스를 자동 생성하시기 바랍니다.
5. 같은 스타일을 `@mixin` 과 `@extend` 로 각각 구현하고, 컴파일된 CSS 를 열어 출력 결과의 차이를 확인하시기 바랍니다.
6. `px` 를 `rem` 으로 변환하는 함수를 작성하시기 바랍니다.
7. Sass 변수로 만든 테마와 CSS 변수로 만든 테마를 각각 구현하고, 실행 중에 색을 바꿀 수 있는지 비교하시기 바랍니다.
8. 위 프로젝트 구조 예시를 참고해 `abstracts`, `base`, `components`, `layout` 폴더 구조를 만들고 `@forward` 로 진입점을 구성하시기 바랍니다.

## 관련 페이지

- [09. CSS 적용 방법과 기본 문법](09-CSS-Basics)
- [23. CSS 변수와 최신 기능](23-CSS-Variables-and-Modern-Features)
- [25. 학습 로드맵과 참고 자료](25-Learning-Roadmap)
