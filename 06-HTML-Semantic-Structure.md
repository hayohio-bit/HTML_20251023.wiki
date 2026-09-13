# 06. 시맨틱 구조

시맨틱(semantic)은 "의미의" 라는 뜻입니다. 시맨틱 마크업이란 각 부분이 무슨 역할을 하는지 태그 이름으로 드러나게 작성하는 방식을 말합니다. 이 페이지에서는 페이지의 큰 틀을 구성하는 시맨틱 태그와 문서 구조를 설계하는 방법을 다룹니다.

## 왜 시맨틱 태그를 쓰는가

다음 두 코드는 브라우저 화면에서 완전히 같게 보입니다.

```html
<!-- 방식 A -->
<div id="header">
  <div id="nav">...</div>
</div>
<div id="content">...</div>
<div id="footer">...</div>

<!-- 방식 B -->
<header>
  <nav>...</nav>
</header>
<main>...</main>
<footer>...</footer>
```

보이는 결과가 같은데도 방식 B 를 권장하는 이유는 다음과 같습니다.

**보조 기술이 구조를 인식합니다.** 스크린 리더는 `<nav>` 를 탐색 영역으로, `<main>` 을 본문으로 인식합니다. 사용자는 "본문으로 바로 이동" 같은 명령으로 메뉴를 건너뛸 수 있습니다. `<div id="nav">` 는 그냥 이름이 nav 인 상자일 뿐이므로 이런 기능이 동작하지 않습니다.

**검색 엔진이 내용의 비중을 판단합니다.** 어느 부분이 본문이고 어느 부분이 반복되는 메뉴인지 구분할 수 있습니다.

**코드를 읽는 사람이 구조를 빨리 파악합니다.** `</div>` 가 수십 개 이어진 파일에서 어떤 닫는 태그가 무엇을 닫는지 찾는 일은 상당한 부담이 됩니다.

## 페이지 구조를 이루는 태그

### 전체 배치

```html
<body>
  <header>
    <h1>사이트 이름</h1>
    <nav>
      <ul>
        <li><a href="/">홈</a></li>
        <li><a href="/about">소개</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <h2>글 제목</h2>
      <section>
        <h3>첫 번째 절</h3>
        <p>내용</p>
      </section>
      <section>
        <h3>두 번째 절</h3>
        <p>내용</p>
      </section>
    </article>

    <aside>
      <h2>관련 글</h2>
      <ul>
        <li><a href="#">다른 글 1</a></li>
      </ul>
    </aside>
  </main>

  <footer>
    <p><small>&copy; 2026 예시 주식회사</small></p>
  </footer>
</body>
```

### `<header>`

머리말 영역입니다. 사이트 로고, 제목, 검색창, 주 메뉴가 들어갑니다.

한 페이지에 여러 개 둘 수 있다는 점이 중요합니다. 페이지 전체의 머리말뿐 아니라 각 `<article>` 이나 `<section>` 안에도 그 구역의 머리말로 넣을 수 있습니다.

```html
<article>
  <header>
    <h2>CSS Grid 완전 정복</h2>
    <p>작성일: <time datetime="2026-09-14">2026년 9월 14일</time></p>
  </header>
  <p>본문 내용...</p>
</article>
```

### `<nav>`

주요 탐색 링크를 담는 영역입니다. 페이지 안의 모든 링크 묶음에 쓰는 태그가 아니라, 사이트의 주 메뉴나 목차처럼 중요한 탐색에만 사용합니다. 바닥글의 짧은 링크 몇 개까지 `<nav>` 로 감쌀 필요는 없습니다.

여러 개를 둔다면 `aria-label` 로 구분해 주는 편이 좋습니다.

```html
<nav aria-label="주 메뉴">
  <ul>...</ul>
</nav>

<nav aria-label="현재 위치">
  <ol>
    <li><a href="/">홈</a></li>
    <li><a href="/guide">가이드</a></li>
    <li>CSS 선택자</li>
  </ol>
</nav>
```

### `<main>`

그 페이지의 핵심 내용을 담습니다. 모든 페이지에 공통으로 나타나는 로고, 메뉴, 바닥글은 여기에 들어가지 않습니다.

`<main>` 은 **한 페이지에 하나만** 있어야 합니다. 그리고 `<article>`, `<aside>`, `<footer>`, `<header>`, `<nav>` 의 자손이 될 수 없습니다.

### `<article>`

그 자체로 독립적으로 배포되거나 재사용될 수 있는 내용입니다. 블로그 글 하나, 뉴스 기사 하나, 상품 카드 하나, 댓글 하나가 각각 `<article>` 입니다.

판단 기준은 "이 부분만 떼어내 다른 곳에 옮겨도 의미가 통하는가" 입니다. 통한다면 `<article>` 이 맞습니다.

```html
<article>
  <h2>2026년 프론트엔드 동향</h2>
  <p>본문...</p>

  <section>
    <h3>댓글</h3>
    <article>
      <h4>김철수</h4>
      <p>좋은 글 감사합니다.</p>
    </article>
    <article>
      <h4>이영희</h4>
      <p>참고가 되었습니다.</p>
    </article>
  </section>
</article>
```

### `<section>`

주제로 묶인 내용의 구획입니다. 문서를 장과 절로 나누는 단위라고 이해하면 됩니다.

`<section>` 에는 **제목 요소를 함께 두어야 합니다.** 제목이 없는 `<section>` 은 문서 구조에서 이름 없는 구획이 되어 의미가 흐려집니다. 제목을 붙일 만한 주제가 없다면 `<section>` 대신 `<div>` 를 쓰는 편이 맞습니다.

`<article>` 과 `<section>` 의 차이를 정리하면 다음과 같습니다.

| 항목 | `<article>` | `<section>` |
| --- | --- | --- |
| 독립성 | 떼어내도 의미가 통합니다 | 전체의 일부입니다 |
| 예 | 블로그 글, 상품 카드, 댓글 | 글의 1장, 소개 구역 |
| 중첩 | 서로 중첩할 수 있습니다 | 서로 중첩할 수 있습니다 |

### `<aside>`

본문과 간접적으로 관련된 부수적인 내용입니다. 사이드바, 광고, 용어 설명 상자, 관련 글 목록이 여기에 해당합니다. 이 부분을 제거해도 본문의 의미가 손상되지 않아야 합니다.

`<aside>` 라는 이름 때문에 화면 옆쪽에 있는 것으로 오해하기 쉽지만, 위치가 아니라 내용의 성격을 기준으로 판단합니다. 본문 중간에 삽입된 참고 상자도 `<aside>` 입니다.

### `<footer>`

바닥글 영역입니다. 저작권 표시, 연락처, 관련 문서 링크가 들어갑니다. `<header>` 와 마찬가지로 여러 개 둘 수 있으며, `<article>` 안에 그 글의 작성자 정보를 담는 `<footer>` 를 넣을 수 있습니다.

### `<address>`

연락처 정보를 나타냅니다. 물리적 주소만이 아니라 이메일, 전화번호, 사회관계망 계정도 포함합니다. 문서 전체의 연락처이거나 가장 가까운 `<article>` 의 작성자 연락처를 의미합니다.

```html
<footer>
  <address>
    문의: <a href="mailto:info@example.com">info@example.com</a><br>
    서울특별시 중구 세종대로 110
  </address>
</footer>
```

임의의 주소를 표시할 때 쓰는 태그가 아닙니다. 배송지 주소를 표시하는 경우에는 `<p>` 를 사용하시기 바랍니다.

## 그 밖의 시맨틱 태그

### `<figure>` 와 `<figcaption>`

본문에서 참조되는 독립적인 자료와 그 설명입니다. [04. 이미지와 링크](04-HTML-Images-and-Links) 에서 자세히 다룹니다.

### `<details>` 와 `<summary>`

접었다 펼 수 있는 영역을 JavaScript 없이 만듭니다.

```html
<details>
  <summary>자주 묻는 질문: 환불은 어떻게 하나요?</summary>
  <p>구매일로부터 7일 이내에 고객센터로 연락 주시기 바랍니다.</p>
</details>

<!-- open 을 지정하면 처음부터 펼쳐진 상태가 됩니다 -->
<details open>
  <summary>배송 안내</summary>
  <p>주문 후 2~3일 내에 발송됩니다.</p>
</details>
```

`<summary>` 는 `<details>` 의 첫 번째 자식이어야 합니다. 삼각형 표시를 없애려면 다음과 같이 지정합니다.

```css
summary { list-style: none; cursor: pointer; }
summary::-webkit-details-marker { display: none; }
```

### `<dialog>`

대화 상자를 나타냅니다. 표시와 숨김은 JavaScript 의 `showModal()` 과 `close()` 메서드로 제어합니다. 모달로 열면 배경 클릭 차단과 포커스 가두기(focus trap)가 브라우저 기본 동작으로 제공됩니다.

```html
<dialog id="confirm-dialog">
  <p>정말 삭제하시겠습니까?</p>
  <form method="dialog">
    <button value="cancel">취소</button>
    <button value="ok">확인</button>
  </form>
</dialog>
```

### `<progress>` 와 `<meter>`

| 태그 | 용도 |
| --- | --- |
| `<progress>` | 작업의 진행률입니다. 업로드 진행 상황 등에 사용합니다 |
| `<meter>` | 정해진 범위 안의 측정값입니다. 디스크 사용량, 점수 등에 사용합니다 |

```html
<progress value="70" max="100">70%</progress>

<meter value="0.6" min="0" max="1" low="0.3" high="0.8" optimum="0.5">60%</meter>
```

### `<template>`

화면에 렌더링되지 않는 내용을 담아 두었다가 JavaScript 로 복제해 사용합니다. 목록 항목의 틀을 미리 정의해 둘 때 쓰입니다.

## 문서 개요와 제목 계층

시맨틱 태그를 썼더라도 제목 태그를 올바르게 쓰지 않으면 문서 구조가 완성되지 않습니다.

HTML5 초안에는 `<section>` 마다 제목 단계가 자동으로 재조정되는 개요 알고리즘(outline algorithm)이 있었으나, **실제 브라우저와 보조 기술은 이 알고리즘을 구현하지 않았습니다.** 따라서 `<section>` 안이라고 해서 `h1` 을 반복해서 쓰면 안 되고, 중첩 깊이에 맞춰 `h1`, `h2`, `h3` 를 직접 지정해야 합니다.

```html
<!-- 권장하지 않는 방식: 모두 h1 입니다 -->
<main>
  <h1>블로그</h1>
  <section>
    <h1>CSS 이야기</h1>
  </section>
</main>

<!-- 권장하는 방식: 계층에 맞게 단계를 지정합니다 -->
<main>
  <h1>블로그</h1>
  <section>
    <h2>CSS 이야기</h2>
    <article>
      <h3>Grid 입문</h3>
    </article>
  </section>
</main>
```

## 본문 바로가기 링크

키보드만 사용하는 사람은 Tab 키로 링크를 하나씩 이동합니다. 메뉴 링크가 20개라면 본문에 도달하기까지 20번을 눌러야 합니다. 이 문제를 해결하는 관행이 본문 바로가기(skip link)입니다.

```html
<body>
  <a href="#main-content" class="skip-link">본문 바로가기</a>
  <header>...</header>
  <main id="main-content">...</main>
</body>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
}

/* 키보드로 포커스가 오면 화면에 나타납니다 */
.skip-link:focus {
  left: 8px;
  top: 8px;
  z-index: 100;
  padding: 8px 16px;
  background: #000;
  color: #fff;
}
```

`display: none` 으로 숨기면 안 됩니다. 포커스를 받을 수 없게 되어 기능 자체가 동작하지 않습니다.

## 시맨틱 태그와 랜드마크

시맨틱 태그 대부분은 대응하는 ARIA 랜드마크 역할(landmark role)을 자동으로 가집니다. 랜드마크란 스크린 리더 사용자가 페이지의 주요 구역 사이를 건너뛰며 이동할 때 사용하는 이정표입니다.

| 태그 | 대응하는 role |
| --- | --- |
| `<header>` (body 직계) | `banner` |
| `<nav>` | `navigation` |
| `<main>` | `main` |
| `<aside>` | `complementary` |
| `<footer>` (body 직계) | `contentinfo` |
| `<form>` (이름이 있는 경우) | `form` |
| `<section>` (이름이 있는 경우) | `region` |

`<header>` 와 `<footer>` 는 `<body>` 의 직계 자식일 때만 랜드마크가 됩니다. `<article>` 안에 넣으면 일반 구역으로 처리됩니다.

시맨틱 태그가 이미 역할을 가지고 있으므로 `<nav role="navigation">` 처럼 중복해서 지정할 필요는 없습니다.

## 레이아웃 설계 예시

실무에서 자주 쓰이는 페이지 골격을 시맨틱 태그로 구성한 예입니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>블로그 - 예시 사이트</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font-family: sans-serif; line-height: 1.6; }
    .skip-link { position: absolute; left: -9999px; }
    .skip-link:focus { left: 8px; top: 8px; background: #000; color: #fff; padding: 8px; z-index: 10; }

    .site-header { background: #222; color: #fff; padding: 16px 24px; }
    .site-header a { color: #fff; text-decoration: none; }
    .site-nav ul { list-style: none; display: flex; gap: 20px; margin: 8px 0 0; padding: 0; }

    .layout { display: grid; grid-template-columns: 1fr 280px; gap: 32px;
              max-width: 1100px; margin: 32px auto; padding: 0 24px; }

    article { border-bottom: 1px solid #eee; padding-bottom: 24px; margin-bottom: 24px; }
    .post-meta { color: #777; font-size: 14px; }

    aside { background: #f7f7f7; padding: 16px; border-radius: 8px; align-self: start; }

    .site-footer { background: #f0f0f0; padding: 24px; text-align: center; }

    @media (max-width: 800px) {
      .layout { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <a href="#main-content" class="skip-link">본문 바로가기</a>

  <header class="site-header">
    <h1><a href="/">개발 블로그</a></h1>
    <nav class="site-nav" aria-label="주 메뉴">
      <ul>
        <li><a href="/">홈</a></li>
        <li><a href="/html">HTML</a></li>
        <li><a href="/css">CSS</a></li>
        <li><a href="/about">소개</a></li>
      </ul>
    </nav>
  </header>

  <div class="layout">
    <main id="main-content">
      <h2>최근 글</h2>

      <article>
        <header>
          <h3>CSS Grid 로 레이아웃 잡기</h3>
          <p class="post-meta">
            <time datetime="2026-09-14">2026년 9월 14일</time> · 5분 분량
          </p>
        </header>

        <p>Grid 는 행과 열을 동시에 다루는 2차원 레이아웃 방식입니다.</p>

        <section>
          <h4>트랙 정의하기</h4>
          <p><code>grid-template-columns</code> 로 열의 개수와 너비를 정합니다.</p>
        </section>

        <footer>
          <p class="post-meta">작성자: 홍길동</p>
        </footer>
      </article>

      <article>
        <header>
          <h3>Flexbox 정렬 정리</h3>
          <p class="post-meta"><time datetime="2026-09-01">2026년 9월 1일</time></p>
        </header>
        <p>Flexbox 는 한 방향으로 요소를 배치하는 1차원 레이아웃 방식입니다.</p>
      </article>
    </main>

    <aside aria-label="사이드바">
      <h2>인기 태그</h2>
      <ul>
        <li><a href="#">CSS</a></li>
        <li><a href="#">HTML</a></li>
        <li><a href="#">접근성</a></li>
      </ul>

      <details>
        <summary>구독 안내</summary>
        <p>RSS 로 새 글을 받아 보실 수 있습니다.</p>
      </details>
    </aside>
  </div>

  <footer class="site-footer">
    <address>
      문의: <a href="mailto:blog@example.com">blog@example.com</a>
    </address>
    <p><small>&copy; 2026 개발 블로그</small></p>
  </footer>
</body>
</html>
```

## 자주 하는 실수

1. **`<main>` 을 여러 개 둡니다.** 한 페이지에 하나만 있어야 합니다.
2. **모든 링크 묶음을 `<nav>` 로 감쌉니다.** 랜드마크가 많아지면 오히려 탐색이 번거로워집니다. 주요 탐색에만 사용하시기 바랍니다.
3. **제목 없는 `<section>` 을 남발합니다.** 단순히 묶기만 할 목적이라면 `<div>` 가 맞습니다.
4. **`<article>` 과 `<section>` 을 겉모양만 보고 고릅니다.** 독립적으로 재사용 가능한지가 기준입니다.
5. **`<section>` 안에서 `h1` 을 반복합니다.** 개요 알고리즘이 구현되지 않았으므로 계층에 맞는 단계를 직접 지정해야 합니다.
6. **시맨틱 태그를 쓰면서 `role` 을 중복 지정합니다.** `<main role="main">` 은 불필요합니다.
7. **본문 바로가기 링크를 `display: none` 으로 숨깁니다.** 포커스를 받지 못해 기능하지 않습니다.

## 연습 과제

1. 자주 방문하는 웹사이트를 하나 골라 개발자 도구로 구조를 확인하고, 어떤 부분이 `header`, `nav`, `main`, `aside`, `footer` 에 해당할지 종이에 그려 보시기 바랍니다.
2. `div` 만으로 만들어진 페이지를 하나 작성한 뒤, 같은 화면을 시맨틱 태그로 다시 작성하시기 바랍니다. 두 코드의 가독성을 비교합니다.
3. 위 종합 예시에서 `<main>` 의 `id` 를 지우고 본문 바로가기 링크를 눌러 보시기 바랍니다. 무엇이 달라지는지 확인합니다.
4. `<details>` 와 `<summary>` 로 자주 묻는 질문 목록을 만드시기 바랍니다.
5. Chrome 확장 도구인 접근성 검사기나 개발자 도구의 Accessibility 탭에서 자신이 만든 페이지의 랜드마크 목록을 확인하시기 바랍니다.

## 관련 페이지

- [01. HTML 기초와 문서 구조](01-HTML-Basics)
- [08. 전역 속성과 웹 접근성](08-HTML-Global-Attributes-and-Accessibility)
- [20. Grid](20-CSS-Grid)
