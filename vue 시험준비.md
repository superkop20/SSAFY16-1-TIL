# Vue Introduction of Vue

## Frontend Development
### client-side frameworks
- 클라이언트 측에서 UI와 상호작용을 개발하기 위해 사용되는 JS기반 프레임워크
- 웹사이트 UI를 효율적으로 만들기 위해 미리 짜놓은 뼈대

필요성
- 단순히 무언가를 읽는곳 > 하는곳으로 변화 / 다루는 데이터의 증가
1. 동적이고 반응적인 웹 애플리케이션 개발
2. 코드 재사용성 증가
3. 개발 생산성 향상

### SPA(Single Page Application)
단일 페이지에서 동작하는 웹 애플리케이션  

작동원리
1. 최초 로드 시, 앱에 필요한 주요 리소스 다운
2. 페이지 갱신에 대해 필요한 데이터만 비동기적으로 전달 받아 화면의 필요한 부분만 동적 갱신
3. JS를 사용하여 클라이언트 측에서 동적으로 콘텐츠를 생성하고 업데이트
  - CSR(client-side rendering) 방식

### CSR
클라이언트에서 콘텐츠를 렌더링 하는 방식(대부분에 적용됨)
- HTML 을 JS로 채우는 방식

작동원리
1. 사용자가 웹사이트 요청 보냄
2. 서버는 최소한의 HTML, JS파일을 클라이언트 전송
3. 클라이언트는 HTML과 JS 다운받음
4. 브라우저가 JS를 실행하여 동적으로 페이지 콘텐츠를 생성
5. 필요한 데이터는 API를 통해 서버로부터 비동기적으로 가져옴

작동 특징
- DOM을 업데이트하고 페이지 렌더링
- 요청에 필요한 데이터만 응답(페이지 갱신 시 새로고침 없는 케이스)

CSR과 SPA의 장점
1. 빠른 페이지 전환
2. 사용자 경험
3. Frontend와 Backend의 명확한 분리

단점
1. 느린 초기 로드 속도
2. SEO(검색 엔진 최적화) 문제

## Vue
사용자 인터페이스를 구축하기 위한 JS 프레임워크  

Vue 학습 이유
1. 낮은 학습 곡선
2. 확장성, 생태계
3. 유연성 및 성능 + etc..

SSAFY 에서의 vue
1. Vue는 React나 Angular에 비해 문법이 간결하고 직관적, 학습 수월
2. 거대하고 활발한 커뮤니티를 가지고 있어 풍부한 문서, 튜토리얼, 예제 및 다양한 리소스를 공유 받을 수 있음

Vue의 2가지 핵심 기능
1. 선언적 렌더링
2. 반응성
- 데이터만 바꾸면 화면 갱신은 Vue가 담당 > DOM 직접 조작 코드 불필요

### Component
> "재사용 가능한 코드 블록"

## Vue tutorial
Vue를 사용하는 2가지 방법
1. CDN 방식
2. NPM 설치 방식 > 이후 진행

### Vue Application 생성
교재 38~44p 실습

### 반응형 상태
ref() 
- 반응형 상태(데이터)를 선언하는 함수
- 일반 JS변수를 vue가 변화를 감지할 수 있는 반응형 객체로 만듦

ref함수
- .value 속성이 있는 ref 객체로 래핑하여 반환하는 함수
- ref로 선언된 변수의 값이 변경되면, 해당 값을 사용하는 템플릿에서 자동 업데이트
- 인자는 어떠한 타입도 가능

### Vue 기본 구조
04, 05번 실습
- 교재 50~53p 참고

**VSC 열린파일 놔두고 새탭 열기 : 마우스 휠클릭**

## 참고
- ref 객체 (.value)
- SEO
- CSR과 SSR

====

# 11.30 학습 정리 — Vue Basic Syntax 1·2
## [오전] Vue Basic Syntax 1

교재 1–82쪽 · [16기_1130_오전_Vue_Basic_Syntax_01](https://edu.ssafy.com/data/upload_files/crossUpload/openLrn/ebook/unzip/A2026112520321398100/index.html)

**목차** 템플릿 구문과 디렉티브 → 동적 속성 바인딩 → 이벤트 처리 → 폼 입력 바인딩 → 참고

### 1. 템플릿 구문과 디렉티브

**선언적 바인딩**은 Vue의 상태에 따라 DOM이 어떤 모습이어야 하는지 HTML 템플릿에 적어 두는 방식이다. 상태가 바뀌면 Vue가 연결된 DOM을 갱신한다.

| 목적 | 문법 | 결과와 주의점 |
| --- | --- | --- |
| 텍스트 보간 | `{{ msg }}` | `msg`를 일반 텍스트로 표시한다. 상태가 바뀌면 표시도 바뀐다. |
| 원시 HTML 렌더링 | `v-html="rawHtml"` | 문자열을 HTML로 삽입한다. 사용자 입력을 넘기면 **XSS** 위험이 있다. |
| 속성 바인딩 | `v-bind:id="dynamicId"` | 콧수염 구문을 HTML 속성에 넣을 수 없으므로 `v-bind`를 사용한다. 값이 `null` 또는 `undefined`이면 해당 속성이 제거된다. |

- 보간과 일반 디렉티브 값에는 **하나의 값으로 평가되는 단일 JavaScript 표현식**을 쓴다. `{{ ok ? 'YES' : 'NO' }}`는 가능하다. `const` 선언이나 `if` 문은 식 자리에 쓸 수 없다.
- **디렉티브**는 `v-`로 시작하며 DOM에 반응형 동작을 적용하는 Vue의 특수 속성이다. `v-on:submit.prevent="onSubmit"`에서 `v-on`은 이름, `submit`은 대상 인자, `.prevent`는 수식어, `onSubmit`은 연결할 값이다.
- 교재에서 제시한 단일 표현식 규칙의 예외는 `v-for`, `v-on`, `v-slot`이다. 예를 들어 `v-on`에는 `count++; log()`처럼 이벤트 때 실행할 문을 작성할 수 있다.

### 2. 동적 속성 바인딩 — `v-bind`

- **`v-bind`**는 Vue 상태를 `src`, `href`, `class`, `style` 같은 HTML 속성에 연결한다. `v-bind:src="imageSrc"`를 `:src="imageSrc"`로 줄일 수 있으며, Vue 3.4 이상에서는 속성명과 변수명이 같을 때 `:src="src"`를 `:src`로 줄일 수 있다.
- **동적 인자** `:[attr]="value"`에서 `attr`이 `'title'`이면 `title` 속성에 `value`가 들어간다. 인자에 공백이나 따옴표를 직접 쓰기 어렵다면 스크립트에서 계산해 넘긴다. HTML에 직접 작성한 템플릿에서는 브라우저가 속성 이름을 소문자로 바꾸므로 대괄호 안 식별자의 대문자에 주의한다. 동적 인자가 `null`이면 해당 바인딩이 제거된다.

```html
<div class="static" :class="[{ active: isActive }, infoClass]">Text</div>
<div :style="{ color: activeColor, fontSize: fontSize + 'px' }">Text</div>
<div :style="[baseStyle, overrideStyle]">Text</div>
```

- **클래스 객체**는 값이 참인 키만 클래스로 적용한다. **클래스 배열**은 여러 클래스 이름을 적용하며 객체와 함께 쓸 수 있다. 첫 줄에서 `isActive`가 `false`이고 `infoClass`가 `'text-primary'`이면 `static text-primary`가 남는다.
- **스타일 객체**의 키는 `fontSize`처럼 camelCase를 권장하며, `'font-size'`처럼 따옴표로 감싼 kebab-case도 가능하다. 스타일 객체 배열은 순서대로 병합하고 같은 속성은 뒤의 값이 우선한다.
- 객체를 만들 때 `fontSize.value + 'px'`를 계산해 넣으면 그 시점의 문자열이 저장된다. 원본 값이 달라질 때 스타일도 다시 계산하려면 템플릿에서 표현식을 쓰거나 오후 교재의 `computed`를 활용한다.

### 3. 이벤트 처리 — `v-on`

**`v-on`**은 DOM 이벤트를 수신해 지정한 코드를 실행한다. `v-on:click`의 단축 문법은 `@click`이다.

| 핸들러 | 예시 | 실행 방식 |
| --- | --- | --- |
| 인라인 | `@click="count++"` | 클릭마다 값을 하나 증가시킨다. 짧은 로직에 적합하다. |
| 메서드 참조 | `@click="handleClick"` | Vue가 메서드를 호출하면서 DOM 이벤트 객체를 첫 인자로 넘긴다. |
| 인자를 지정한 호출 | `@click="warn('경고', $event)"` | 지정한 값과 원래 이벤트를 함께 전달한다. `$event`는 함수의 인자 순서에 맞춰 원하는 위치에 둘 수 있다. |

`event.target`은 이벤트가 실제로 시작된 요소이고, `event.currentTarget`은 현재 실행 중인 리스너가 연결된 요소다. 버튼 안의 아이콘을 클릭했다면 `target`은 아이콘, 버튼 리스너의 `currentTarget`은 버튼이다.

| 수식어 | 동작 |
| --- | --- |
| `.stop` | 버블링 등 이벤트 전파를 중단한다. 자식의 클릭이 부모 리스너까지 도달하는 것을 막는다. |
| `.prevent` | 폼 제출이나 링크 이동 같은 브라우저 기본 동작을 취소한다. 이벤트는 부모로 전파될 수 있다. |
| `.self` | 이벤트가 리스너를 단 요소에서 직접 발생한 경우에만 뒤의 처리를 진행한다. |
| `.enter`, `.ctrl.enter` | `@keyup.enter`는 Enter 키를 놓을 때, `@keydown.ctrl.enter`는 Ctrl을 누른 채 Enter를 누를 때 실행한다. |

수식어는 **작성 순서**대로 적용된다. `@click.prevent.self`는 자식 클릭의 기본 동작도 먼저 취소한다. `@click.self.prevent`는 요소 자신을 클릭했을 때만 기본 동작을 취소한다. 링크에 `@click.stop.prevent`를 쓰면 연결한 핸들러가 실행되며, 부모 클릭 리스너와 링크 이동은 일어나지 않는다.

### 4. 폼 입력 바인딩 — `v-model`

**`v-model`**은 폼 요소와 Vue 상태를 양방향으로 연결한다. 텍스트 입력 기준으로 `:value`는 **상태 → 입력 요소**, `@input`은 **사용자 입력 → 상태**를 담당한다. 아래 두 입력은 평소에는 같은 `message`를 표시하고, 입력 이벤트가 발생하면 해당 상태를 갱신한다.

```js
const message = ref('')
const onInput = (event) => {
  message.value = event.currentTarget.value
}
```

```html
<input :value="message" @input="onInput">
<input v-model="message">
<p>{{ message }}</p>
```

| 폼 요소 | 연결하는 속성 / 이벤트 | 상태 예시 |
| --- | --- | --- |
| 텍스트 입력, `textarea` | `value` / `input` | 문자열 |
| 체크박스, 라디오 버튼 | `checked` / `change` | 단일 체크박스는 불리언, 여러 체크박스는 선택된 `value`를 담는 배열, 라디오는 선택한 항목의 값 |
| `select` | `value` / `change` | 초기 상태와 일치하는 `option`이 없으면 선택되지 않은 상태로 표시 |

- **`.lazy`**는 `input` 대신 `change` 시점에 반영한다. **`.number`**는 `parseFloat()`로 변환하고 실패하면 문자열을 유지한다. `type="number"`에는 자동 적용된다. **`.trim`**은 양끝 공백을 없앤다. `v-model.trim.lazy`처럼 연결할 수 있다.

### 5. 참고 — `$`, IME, ref 자동 해제

- **`$` 접두어**는 Vue가 제공하는 기능을 사용자 정의 상태·메서드와 구별한다. `$event`는 인라인 이벤트 핸들러에 제공되는 값이다. 사용자 정의 이름에서 `$`와 `_` 접두어는 피하고, Vue의 `_` 내부 속성을 직접 사용하지 않는다.
- **IME(Input Method Editor)**는 한글처럼 입력 중 글자를 조합하는 입력기다. `v-model`은 조합 중간값을 갱신하지 않고 조합 완료 후 값을 반영한다. 자동완성처럼 중간값도 필요하면 `:value`와 `@input`으로 직접 처리한다. 조합 중 Enter의 중복 실행은 `event.isComposing`이 참일 때 무시하는 방식으로 방지할 수 있다.
- **Ref unwrap**은 템플릿의 최상위 `ref`에 자동으로 적용되는 `.value` 접근이다. 일반 객체 `const obj = { id: ref(0) }`는 `{{ obj.id + 1 }}`에서 `obj.id`가 ref 객체로 남아 `[object Object]1`이 된다. `const { id } = obj`로 꺼내 템플릿의 최상위 값으로 노출하면 `{{ id + 1 }}`은 `1`이다. 중첩 ref가 보간식의 **최종 평가값**인 `{{ obj.id }}`에서는 `0`으로 표시된다.

### 시험 대비 핵심

- **`{{ }}`는 텍스트**, **`v-html`은 HTML**, **`v-bind`는 HTML 속성**을 연결한다.
- `v-bind`의 단축 기호는 `:`, `v-on`은 `@`다. `:[attr]`은 속성 **이름**을 실행 시점에 결정한다.
- `:class` 객체는 참인 키를 클래스에 추가한다. `:style` 배열에서 속성이 겹치면 뒤의 객체가 우선한다.
- 메서드명만 연결하면 이벤트가 자동 전달된다. 인라인 호출에서 직접 넘기려면 `$event`를 쓴다.
- `.stop`은 **이벤트 전파**, `.prevent`는 **브라우저 기본 동작**을 제어한다. `.self`를 함께 쓸 때는 순서가 결과에 영향을 준다.
- 텍스트의 `v-model`은 `:value`와 `@input`의 두 흐름을 묶는다. 요소 종류와 IME 조합 상태에 따라 갱신 시점을 구분한다.

====

## [오후] Vue Basic Syntax 2

교재 1–89쪽 · [16기_1130_오후_Vue_Basic_Syntax_02](https://edu.ssafy.com/data/upload_files/crossUpload/openLrn/ebook/unzip/A2026112520334381300/index.html)

**목차** 계산된 속성 → 조건부 렌더링 → 리스트 렌더링 → 감시자 → 생명주기 훅 → 스타일 가이드 → 참고

### 1. 계산된 속성과 메서드 — `computed()`

**`computed()`**는 반응형 원본에서 파생된 값을 계산하는 **computed ref**를 만든다. Vue는 계산 과정에서 읽은 반응형 데이터의 의존성을 자동 추적한다. 의존성이 그대로면 다음 접근에서 저장한 값을 재사용하고, 바뀌면 다음 접근 시 다시 계산한다.

```js
const todos = ref([{ text: 'Vue 실습' }])
const restOfTodos = computed(() => {
  return todos.value.length > 0 ? '아직 남았다' : '퇴근!'
})
```

스크립트는 `restOfTodos.value`, 템플릿은 `{{ restOfTodos }}`로 읽는다. 할 일을 모두 제거하면 길이가 0이 되어 `퇴근!`이 표시된다. `todos`와 무관한 상태로 화면만 다시 렌더링되면 저장한 계산 결과를 재사용한다.

| 구분 | 실행 시점 | 적합한 용도 |
| --- | --- | --- |
| `computed` | 의존성이 그대로면 캐시를 재사용 | 여러 곳에서 읽는 파생 값, 필터링된 목록 |
| 메서드 | 호출할 때마다 실행. 템플릿에서 호출하면 재렌더링 때 다시 호출 | 인자가 필요한 계산, 클릭 같은 동작 처리 |

### 2. 조건부 렌더링 — `v-if`와 `v-show`

`v-if`부터 조건을 검사하고, 해당하지 않으면 바로 뒤의 `v-else-if`, `v-else`로 넘어간다. 여러 요소를 한 조건으로 묶을 때는 `<template v-if="조건">`을 쓴다. `<template>` 자체는 화면에 렌더링되지 않는다.

| 기준 | `v-if` | `v-show` |
| --- | --- | --- |
| 조건이 거짓일 때 | 해당 요소가 DOM에 없다. | DOM에 남고 CSS `display: none`으로 숨긴다. |
| 비용 | 처음부터 거짓이면 생성하지 않는다. 전환 시 생성·제거 비용이 든다. | 처음에 렌더링한다. 전환 시 CSS만 바꾼다. |
| 적합한 경우 | 로그인 여부에 따라 표시하는 메뉴처럼 조건이 드물게 바뀌는 경우 | 탭·드롭다운처럼 자주 열고 닫는 경우 |
| 제약 | `<template>`, `v-else-if`, `v-else` 사용 가능 | `<template>` 및 `v-else`와 함께 쓸 수 없음 |

### 3. 리스트 렌더링 — `v-for`, `key`, `v-if`

- **`v-for`**는 소스에서 각 항목을 꺼내 요소나 `<template>` 블록을 반복 렌더링한다. 배열은 `(item, index) in items`, 객체는 `(value, key, index) in object` 순서다. `n in 5`는 **1부터 5까지**이며 배열의 인덱스는 0부터다. 중첩 반복의 안쪽에서는 바깥쪽의 항목을 참조할 수 있다.
- **`key`**는 Vue가 이전 가상 DOM과 새 가상 DOM에서 같은 항목을 찾는 식별자다. `:key="item.id"`처럼 추가·삭제·정렬 후에도 변하지 않는 고유 문자열이나 숫자를 쓴다. 인덱스를 키로 쓰면 맨 앞 항목 삭제 후 같은 자리의 DOM이 다른 데이터에 재사용되어 입력값이나 체크 상태가 다른 항목에 붙을 수 있다.
- **Vue 3에서는 동일 요소의 `v-if`가 `v-for`보다 먼저 평가**되므로 `v-if="!todo.isCompleted"`에서 반복 변수 `todo`를 읽을 수 없다. 교재에서 소개한 두 가지 해법은 필터링된 배열을 `computed`로 먼저 만들거나, 반복과 조건을 서로 다른 요소에 두는 것이다. Vue 2의 우선순위는 반대다.

```js
const incompleteTodos = computed(() => {
  return todos.value.filter((todo) => !todo.isCompleted)
})
```

```html
<li v-for="todo in incompleteTodos" :key="todo.id">{{ todo.name }}</li>

<!-- 반복이 먼저 감싸고, 내부에서 각 항목의 조건을 검사하는 방식 -->
<template v-for="todo in todos" :key="todo.id">
  <li v-if="!todo.isCompleted">{{ todo.name }}</li>
</template>
```

### 4. 감시자 — `watch()`

**`watch(source, callback)`**은 지정한 반응형 소스가 변하면 콜백을 실행한다. 소스에는 `ref`나 값을 반환하는 함수를 넘긴다. 콜백 인자는 **새 값, 이전 값** 순서다.

```js
const count = ref(0)
watch(count, (newValue, oldValue) => {
  console.log(newValue, oldValue) // 처음 0 → 1로 바뀌면 1, 0
})
```

- `watch([foo, bar], ([newFoo, newBar], [oldFoo, oldBar]) => { /* 처리 */ })`처럼 여러 소스를 넘기면 콜백의 새 값과 이전 값도 각각 같은 순서의 배열로 받는다. `ref` 배열·객체 자체를 소스로 삼아 `push()`나 속성 수정 같은 내부 변경까지 감시하려면 `{ deep: true }` 옵션을 준다.
- **`computed`는 표시할 파생 값**을 만든다. **`watch`는 값이 바뀔 때 수행할 작업**에 쓴다. 필터링된 목록이나 문자열 길이에는 `computed`, API 요청·`localStorage` 저장·변경 로그에는 `watch`가 적합하다.

### 5. 생명주기 훅과 Vue 스타일 가이드

**생명주기 훅**은 컴포넌트가 생성·마운트·갱신·소멸하는 각 단계에 실행할 함수를 등록하는 API다.

| 훅 | 실행 시점 | 교재에서 다룬 용도 |
| --- | --- | --- |
| `onMounted()` | 초기 렌더링 후 DOM에 마운트된 뒤 | 초기화, 첫 API 요청 |
| `onUpdated()` | 반응형 데이터에 따른 DOM 갱신 직후 | 갱신된 결과 확인 |
| `onUnmounted()` | 컴포넌트가 제거된 뒤 | 소멸 단계에 수행할 로직 등록 |

- **Cat API 예제 흐름**은 `onMounted(getCatImage)` → Axios `GET` → `response.data[0].url`을 `imgUrl.value`에 저장 → `v-if="imgUrl"`로 이미지를 생성 → `:src="imgUrl"`로 주소 반영이다. 버튼에 `@click="getCatImage"`를 연결해 다시 요청할 수 있다.
- **Vue Style Guide**의 우선순위는 **A 필수**(오류 방지), **B 적극 권장**(가독성과 개발 경험), **C 권장**(일관성), **D 주의 필요**(잠재적 위험)다. 교재의 A 규칙은 `v-for`에 `key` 지정, 같은 요소에 `v-if`와 `v-for`를 함께 두지 않기다.

### 6. 참고 — 계산·배열·훅의 제약과 Todo 구현

- `computed`의 결과는 **읽기 전용 파생 값**으로 취급하고 원본 상태를 갱신한다. `sort()`·`reverse()`가 필요하면 `[...numbers.value].sort((a, b) => a - b)`처럼 복사본을 처리한다. ES2023의 `toSorted()`·`toReversed()`도 새 배열을 반환한다.
- `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`는 **원본 배열을 변경**한다. `filter`, `concat`, `slice`는 **새 배열을 반환**한다. 보기용 필터 결과는 `computed`로 만들고, 중첩 `v-for`에서 각 하위 배열을 인자로 넘겨야 한다면 `evenNumbers(numbers)` 같은 메서드를 사용할 수 있다.
- 훅은 **`setup()`에서 동기적으로 등록**한다. `setTimeout()` 안에서 훅을 늦게 등록하면 Vue가 해당 컴포넌트의 훅으로 연결하지 못한다. 동기적으로 등록한 `onMounted`의 콜백에서 API를 요청할 수 있다. `onUpdated` 내부에서 반응형 상태를 다시 바꾸면 렌더링이 반복될 수 있으므로 특정 상태의 변경에 따른 작업은 `watch`에서 처리한다.
- **Todo 예제 흐름**은 `v-model.trim`으로 입력 연결 → `@submit.prevent`로 기본 제출 차단 → 빈 입력이면 종료 → 새 고유 ID와 텍스트로 `push()` → 입력 초기화다. `v-for`와 `:key="todo.id"`로 그린 각 행의 삭제 버튼은 항목을 전달하며, `filter()`로 그 항목만 뺀 배열을 상태에 다시 할당한다.

### 시험 대비 핵심

- **`computed`는 의존성을 추적하고 파생 값을 캐싱**, **메서드는 호출마다 실행**, **`watch`는 지정한 소스가 바뀌면 작업 실행**이다.
- `v-if`는 DOM 요소를 생성·제거하고, `v-show`는 DOM을 유지하며 `display`를 변경한다.
- `v-for`의 `key`에는 순서가 바뀌어도 유지되는 항목 ID를 쓴다. `index`는 현재 위치만 표현한다.
- 같은 요소에서는 **Vue 3의 `v-if`가 `v-for`보다 먼저** 평가된다. `computed`로 미리 필터링하거나 반복과 조건을 다른 요소에 둔다.
- `watch` 콜백 인자 순서는 **새 값 → 이전 값**이다. 소스가 여러 개면 콜백도 같은 순서의 배열을 받는다.
- `onMounted`는 마운트 뒤, `onUpdated`는 DOM 갱신 뒤 실행된다. 둘 다 `setup()`에서 동기적으로 등록한다.

====
# Vue Single-File Components — SFC, Vite와 컴포넌트 구조

## 1. 컴포넌트와 SFC

**컴포넌트**는 독립적으로 다룰 수 있는 재사용 가능한 UI 코드 블록이다. 화면을 헤더, 본문, 목록 등으로 나누고 조립하면, 앱은 루트에서 하위 컴포넌트로 이어지는 **트리**가 된다.

**SFC(Single-File Component)**는 컴포넌트의 화면 구조, 로직, 스타일을 하나의 `.vue` 파일로 묶는 형식이다. 브라우저에서 실행하려면 `.vue` 파일을 컴파일해야 한다.

- **미리보기:** Vue SFC Playground
- **개발 서버 및 배포 빌드:** Vite

| 블록 | 역할과 작성 규칙 |
| --- | --- |
| `<template>` | 화면 구조와 바인딩을 정의한다. SFC 파일 하나에 최상위 템플릿 블록은 최대 하나다. |
| `<script setup>` | 컴포넌트 로직을 정의한다. 파일당 최대 하나이며, 스크립트 내용은 인스턴스마다 실행된다. 최상위 선언과 import는 같은 파일의 템플릿에서 바로 쓸 수 있다. |
| `<style>` | CSS를 정의한다. 여러 블록을 둘 수 있고, `scoped`를 붙이면 선택자의 적용 범위를 해당 컴포넌트로 좁힌다. |

- **일반적인 블록 순서:** `template → script → style`
- **`setup()`**: 템플릿에서 사용할 값을 `return`으로 노출한다.
- **`<script setup>`**: 최상위 선언과 import를 템플릿에 자동으로 노출한다.

```vue
<template>
  <p class="greeting">{{ message }}</p>
</template>

<script setup>
import { ref } from 'vue'
const message = ref('Hello Vue!')
</script>

<style scoped>
.greeting {
  color: red;
}
</style>
```

템플릿에서 최상위 ref인 `message`가 자동으로 풀려 빨간색 글씨로 표시된다. 스크립트에서 값을 읽거나 바꿀 때는 `message.value`를 사용한다.

## 2. 빌드 도구와 프로젝트 생성

| 용어 | 역할 |
| --- | --- |
| **Node.js** | V8 기반 JavaScript 실행 환경. 브라우저 밖에서 Vite와 npm을 실행한다. |
| **npm** | Node.js의 패키지 관리자다. 레지스트리의 패키지를 설치하고 프로젝트 의존성과 스크립트를 관리한다. |
| **Vite** | 개발 서버와 배포용 빌드를 제공하는 프런트엔드 도구다. 개발 중 필요한 모듈을 제공하고 코드 수정 사항을 빠르게 반영한다. |
| **모듈 / 번들러** | 모듈은 분리된 코드 단위다. 번들러는 모듈 간 의존성을 분석해 하나 이상의 배포용 파일로 묶고 최적화한다. |

**프로젝트 생성 → 의존성 설치 → 개발 실행 → 배포 빌드**

```sh
node -v
npm create vue@latest
cd vue-project
npm install
npm run dev

# 배포용 산출물 생성
npm run build
```

- **예제 환경:** Node.js 22 계열은 **22.18 이상**, 24 계열은 **24.12 이상**. 백엔드는 Django를 사용한다.
- **생성 옵션:** 기본 이름 `vue-project`, JavaScript 사용(TypeScript **No**), 추가·실험 기능 선택 없음, 예시 코드 포함.
- `npm install`은 `package.json`이 있는 프로젝트 루트에서 실행한다. 개발 서버를 실행한 뒤에는 터미널에 표시되는 주소로 접속한다.
- **빌드 흐름:** import 관계 분석 → 의존성 그래프 생성 → SFC 변환 → **트리 셰이킹**으로 미사용 코드 제거 → 번들링·압축 → `dist/`에 HTML, JavaScript, CSS 출력.
- **번들러:** Rolldown(예제 Vite 환경).

## 3. 프로젝트 구조와 패키지 관리

| 경로 | 역할 |
| --- | --- |
| `index.html` | 프로젝트 루트의 HTML 진입점. `#app` 요소와 `/src/main.js`를 읽는 모듈 스크립트를 둔다. |
| `src/main.js` | Vue 앱을 초기화하고 필요한 설정을 적용한다. `createApp(App).mount('#app')`으로 루트 컴포넌트를 DOM에 연결한다. |
| `src/App.vue` | 루트 컴포넌트. 공통 레이아웃과 하위 컴포넌트를 배치한다. |
| `src/components/` | 다른 컴포넌트에서 import해 쓸 재사용 가능한 `.vue` 파일을 둔다. |
| `public/` | 이름을 유지할 정적 자원. 빌드할 때 그대로 복사되며 `public/icon.png`는 `/icon.png`로 참조한다. |
| `src/assets/` | 소스에서 import하는 이미지, CSS, 폰트 등을 둔다. 빌드 변환과 최적화 대상이며 출력 파일명에 해시가 붙을 수 있다. |
| `vite.config.js` | Vite 플러그인, 개발 서버, 빌드 옵션, `@` → `src` 경로 별칭 등을 설정한다. |
| `jsconfig.json` | 편집기가 `@/` 같은 경로 별칭을 이해하도록 돕는다. |

**마운트 순서**는 브라우저가 `index.html`을 로드 → 모듈 스크립트로 `main.js` 실행 → `App.vue`를 가져와 앱 생성 → `#app` 내부에 루트와 하위 컴포넌트 렌더링이다. **SPA**에서는 이 HTML 안에서 내용이 바뀐다.

| 항목 | 기록하거나 저장하는 것 |
| --- | --- |
| `package.json` | 프로젝트 이름·버전·스크립트와 필요한 패키지의 **허용 버전 범위**. 예를 들어 `^3.5.42`는 3.5.42 이상 4.0.0 미만을 허용한다. |
| `package-lock.json` | 실제로 결정된 직접·간접 의존성의 **정확한 버전**. 팀과 배포 환경에서 같은 의존성 구성을 재현하는 데 쓰며 npm이 관리한다. |
| `node_modules/` | 설치된 **실제 패키지 파일**. `npm install`로 다시 생성할 수 있어 Git 추적과 과제 압축에서 제외한다. |

## 4. 부모에서 자식 컴포넌트 사용하기

1. 부모 템플릿에서 자식을 배치할 위치를 정한다.
2. `src/components/MyComponent.vue`처럼 자식 파일을 만든다.
3. 부모의 `<script setup>`에서 파일을 import하고 템플릿에 태그로 쓴다.

```vue
<!-- App.vue -->
<template>
  <div>
    <h1>App.vue</h1>
    <MyComponent />
  </div>
</template>

<script setup>
import MyComponent from '@/components/MyComponent.vue'
</script>
```

이 예에서 `@`는 `src` 별칭이다. `MyComponent`가 `MyComponentItem`을 import하고 템플릿에 세 번 쓰면 같은 정의로 세 인스턴스를 렌더링한다. Vue DevTools의 Components 트리에서 `App → MyComponent → MyComponentItem` 관계와 반복된 인스턴스를 확인할 수 있다.

## 5. 추가 주제 — Virtual DOM과 Vue API

### Virtual DOM

**Virtual DOM**은 화면 구조를 표현하는 메모리상의 노드 트리다. Vue는 **템플릿을 렌더 함수로 컴파일 → 가상 노드 트리 생성 → 실제 DOM에 마운트**한다. 이후 사용한 반응형 상태가 바뀌면 렌더 함수를 다시 실행하고, 이전 트리와 새 트리의 차이를 비교해 필요한 부분을 실제 DOM에 반영한다.

Vue가 관리하는 화면은 반응형 상태와 템플릿으로 갱신한다. DOM을 직접 수정하면 Vue가 관리하는 상태와 화면이 어긋날 수 있다.

- **DOM 요소 참조:** 입력에 포커스를 주는 작업에는 `useTemplateRef()`(Vue 3.5 이상)를 사용한다.

```vue
<template>
  <input ref="my-input" />
</template>

<script setup>
import { onMounted, useTemplateRef } from 'vue'

const input = useTemplateRef('my-input')
onMounted(() => {
  input.value?.focus()
})
</script>
```

템플릿의 `ref` 이름과 `useTemplateRef()`의 인자를 맞춘다. 마운트 후 콜백에서 `input.value`로 실제 요소에 접근한다.

### Composition API와 Options API

| 방식 | 코드 구성 | 권장 용도 |
| --- | --- | --- |
| **Composition API** | `ref()`, `onMounted()` 등으로 관련 로직을 구성한다. ref 값 갱신은 `count.value++`. | 규모 있는 SFC 앱, 로직 재사용 |
| **Options API** | `data`, `methods`, `mounted` 등 옵션별로 로직을 나눈다. 메서드의 상태 갱신은 `this.count++`. Vue 3에서도 지원한다. | 빌드 도구가 없거나 복잡성이 낮은 프로젝트 |

## 6. 참고 — 단일 루트, scoped CSS, 스캐폴딩, 패키지 관리

- **단일 루트 요소**. 루트 요소가 하나면 부모가 넘긴 `class`·`style`이 적용될 위치가 명확하다. Vue 3는 한 `<template>` 블록 안에 여러 루트 요소도 허용한다.
- **scoped CSS**. Vue는 요소에 `data-v-…` 속성을 붙이고 선택자를 `div[data-v-…]`처럼 변환해 범위를 제한한다. 자식 컴포넌트 **루트 요소**에는 레이아웃 조정을 위해 부모와 자식의 scoped 스타일이 모두 적용될 수 있다. `scoped`를 생략한 스타일 블록은 전역에 영향을 줄 수 있다.
- **스캐폴딩**은 프로젝트 시작에 필요한 폴더, 설정 파일과 초기 코드를 자동으로 생성하는 과정이다. `npm create vue@latest`가 대표 예다. SFC는 관련 HTML·JS·CSS를 기능 단위로 함께 관리해 관심사를 나눈다.
- **패키지 추가:** 프로젝트 루트에서 `npm install 패키지명`을 실행하면 npm이 의존성 파일을 갱신한다. 설치 상태가 의심되면 `npm install`로 `node_modules/`를 다시 구성할 수 있다.

## 시험 대비 핵심

- **SFC**는 컴포넌트의 구조·로직·스타일을 한 `.vue` 파일에 묶는다. `<script setup>`의 최상위 선언은 별도 `return` 없이 템플릿에 노출된다.
- **Node.js는 실행 환경**, **npm은 패키지 관리자**, **Vite는 개발 서버와 빌드 도구**다. `npm run dev`는 개발 서버를 실행하고, `npm run build`는 `dist/`를 만든다.
- **`package.json`은 의존성 범위**, **`package-lock.json`은 결정된 버전**, **`node_modules/`는 실제 파일**을 담는다.
- **`index.html → main.js → App.vue → 하위 컴포넌트`** 순서로 연결된다. `main.js`가 `#app`에 마운트한다.
- **Virtual DOM**은 새 가상 트리와 이전 가상 트리를 비교해 실제 DOM에 필요한 변경을 반영한다. 요소 참조가 필요하면 템플릿 ref를 연결하고 마운트 후 접근한다.
- **`<style scoped>`**는 스타일의 적용 범위를 좁힌다. 자식의 루트 요소는 부모의 scoped 스타일도 적용될 수 있는 예외다.

====
# Vue Component State Flow — Props, Emit, 컴포넌트 v-model

## 1. 상태 소유권과 단방향 흐름

여러 컴포넌트가 같은 데이터를 쓰면 **공통 부모가 원본 상태를 관리**한다. 부모는 **props**로 현재 값을 내려주고, 자식은 **emit**으로 발생한 일이나 변경 요청을 알린다. 상태를 바꾸는 코드는 원본을 가진 부모에 둔다.

| 방향 | 수단 | 예시 |
| --- | --- | --- |
| 부모 → 자식 | **Props** | 부모가 Todo 항목을 자식에게 전달한다. |
| 자식 → 부모 | **컴포넌트 이벤트** | 삭제 버튼을 누르면 자식이 부모에게 항목 ID를 전달한다. |
| 부모 → 자식 | **갱신된 Props** | 부모가 목록에서 항목을 지우면 새 목록이 화면에 반영된다. |

Props는 **읽기 전용 입력값**이다. 부모 상태가 바뀌면 자식의 props가 최신 값으로 갱신된다. 자식에서 `props.myMsg = '새 값'`처럼 재할당하면 Vue가 경고하고 대입을 무시한다. **객체·배열의 내부 값**은 참조를 공유하므로 자식에서 바꾸면 부모 원본까지 달라질 수 있다. 이 경우에도 자식은 변경 요청을 이벤트로 보낸다.

## 2. Props 선언과 전달

자식의 `<script setup>`에서 **`defineProps()`**로 받을 입력을 선언한다. 배열 문법은 이름만 지정하고, 객체 문법은 타입·필수 여부·기본값까지 지정할 수 있다. `defineProps()`는 컴파일러 매크로라 import 없이 쓴다.

- **선언과 접근:** JavaScript에서는 `myMsg`처럼 **camelCase**를 쓴다. 스크립트에서는 반환된 객체의 `props.myMsg`로 접근하고, 템플릿에서는 `{{ myMsg }}`로 바로 읽을 수 있다. Vue 3.5 이상에서는 `defineProps()`에서 직접 구조 분해한 변수도 같은 `<script setup>` 안에서 반응성을 유지한다.
- **부모의 전달:** HTML 속성은 `my-msg`처럼 **kebab-case**로 쓴다.
- **손자에게 전달:** 중간 자식이 받은 값을 `<ParentGrandChild :my-msg="myMsg" />`로 다시 넘긴다. 손자도 `myMsg`를 선언한다. 각 단계가 동적으로 연결되어 있으면 최초 부모의 값이 바뀔 때 모두 갱신된다.

```vue
<!-- Parent.vue의 템플릿. name의 초기값은 ref('Alice') -->
<ParentChild my-msg="안녕하세요" :dynamic-props="name" />
```

```vue
<!-- ParentChild.vue -->
<template>
  <p>{{ myMsg }} {{ dynamicProps }}</p>
</template>

<script setup>
const props = defineProps({
  myMsg: String,
  dynamicProps: String,
})
</script>
```

처음에는 `안녕하세요 Alice`가 표시된다. 부모의 `name`이 `Bella`로 바뀌면 `안녕하세요 Bella`가 된다. 이름만 선언할 때는 `defineProps(['myMsg', 'dynamicProps'])`를 쓸 수 있다.

### 목록의 각 항목 전달

```vue
<ParentItem
  v-for="item in items"
  :key="item.id"
  :my-prop="item"
/>
```

`:key`는 Vue가 목록에서 항목을 식별하는 데 사용한다. 자식이 받는 데이터는 `:my-prop`에 지정한 객체다. 자식에서 `defineProps({ myProp: Object })`로 선언하면 `myProp.id`와 `myProp.name`을 표시할 수 있다.

## 3. 컴포넌트 이벤트

**Emit**은 자식이 직접 부모에게 사용자 정의 이벤트를 발신하는 기능이다. 부모는 **자식 컴포넌트 태그**의 `v-on` 또는 `@`로 이벤트를 수신하고 핸들러를 실행한다.

| 위치 | 문법 | 역할 |
| --- | --- | --- |
| 자식 템플릿 | `$emit('someEvent', value)` | 이벤트 이름과 추가 인자를 발신한다. |
| 자식 스크립트 | `const emit = defineEmits(['someEvent'])` | 이벤트를 선언하고 스크립트에서 호출할 발신 함수를 얻는다. |
| 부모 템플릿 | `<ParentChild @some-event="handleEvent" />` | 자식이 발신한 이벤트를 수신한다. |

선언·발신에는 **camelCase**(`someEvent`), 부모 템플릿의 수신에는 **kebab-case**(`@some-event`)를 쓴다. `defineEmits()`도 import 없이 쓰는 컴파일러 매크로다.

### 이벤트 인자

`emit('emitArgs', 1, 2, 3)`을 실행하면 `@emit-args="getNumbers"`로 받은 부모 핸들러가 `getNumbers(1, 2, 3)` 형태로 호출된다. `function getNumbers(...args)`로 받으면 `args`는 `[1, 2, 3]`이다.

### 손자에서 부모 상태 바꾸기

컴포넌트 이벤트는 **DOM 이벤트처럼 버블링하지 않는다**. 손자가 발신한 이벤트는 직접 부모가 받고, 더 위로 보낼 때는 중간 컴포넌트가 다시 발신한다.

```vue
<!-- ParentChild.vue의 핵심 코드. 부모는 @update-name으로 수신 -->
<template>
  <ParentGrandChild :my-msg="myMsg" @update-name="forwardUpdate" />
</template>

<script setup>
import ParentGrandChild from './ParentGrandChild.vue'

defineProps({ myMsg: String })
const emit = defineEmits(['updateName'])

function forwardUpdate() {
  emit('updateName')
}
</script>
```

1. `ParentGrandChild`에서 버튼을 누르면 `emit('updateName')`을 실행한다.
2. `ParentChild`가 `@update-name`으로 받고 `forwardUpdate()`로 다시 발신한다.
3. `Parent`가 수신해 `name.value = 'Bella'`로 원본을 변경한다. 이 값을 동적 prop으로 받는 화면도 함께 갱신된다.

## 4. 참고 — 타입, 객체 선언, 컴포넌트 v-model

### 정적 값과 동적 바인딩

| 부모 템플릿의 속성 | 자식에 전달되는 값 |
| --- | --- |
| `num-props="1"` | 문자열 `'1'` |
| `:num-props="1"` | 숫자 `1` |
| `is-done="false"` | 비어 있지 않은 문자열 `'false'`. 조건식에서는 참으로 평가된다. |
| `:is-done="false"` | Boolean 값 `false` |
| `is-done` | 해당 prop을 `Boolean`으로 선언했다면 `true` |
| `:my-prop="item"` | 표현식 `item`의 값. 객체·배열이나 반응형 상태를 넘길 때 사용한다. |

**`:`는 `v-bind`의 축약형**이다. 따옴표 안이 JavaScript 표현식으로 평가되므로, 상수라도 숫자·불리언·객체·배열을 실제 타입으로 전달할 수 있다.

### Props와 Emit의 객체 선언

```js
defineProps({
  label: { type: String, required: true },
  size: { type: Number, default: 10 },
  value: [String, Number],
})

const emit = defineEmits({
  click: null,
  submit: ({ email, password }) => Boolean(email && password),
})
```

- **Props:** `type`은 허용 타입, `required`는 필수 여부, `default`는 기본값이다. `[String, Number]`는 두 타입을 허용한다. 전달한 값이 선언을 위반하면 개발 환경에서 경고가 표시된다.
- **Emit:** 객체의 키는 이벤트 이름이다. `null`은 인자를 검사하지 않는다. 검증 함수는 추가 인자를 받고, 예시의 `submit`은 이메일과 비밀번호가 둘 다 있으면 `true`를 반환한다.

### 컴포넌트 v-model

**컴포넌트 `v-model`**은 부모의 값 전달과 자식의 변경 이벤트 수신을 한 문법으로 묶는다.

```vue
<!-- Parent.vue의 템플릿. searchText는 부모의 ref('') -->
<ParentInput v-model="searchText" />
```

```vue
<!-- ParentInput.vue -->
<template>
  <input v-model="model" />
</template>

<script setup>
const model = defineModel()
</script>
```

1. 부모의 `searchText`가 **`modelValue` prop**으로 내려간다.
2. 자식의 `defineModel()`이 반환한 ref에 `<input>`을 연결한다. `defineModel()`은 import 없이 쓰는 매크로다.
3. 사용자가 입력해 자식의 ref가 바뀌면 **`update:modelValue` 이벤트**가 발신된다. 부모의 `v-model`이 새 값을 받아 `searchText`를 갱신한다.

부모 템플릿에서 두 연결을 풀어 쓰면 다음과 같다.

```vue
<ParentInput
  :model-value="searchText"
  @update:model-value="searchText = $event"
/>
```

## 시험 대비 핵심

- **Props는 아래로, 이벤트는 위로.** 원본 상태는 소유 컴포넌트에서 갱신한다.
- Props는 읽기 전용이다. 객체·배열 prop의 내부를 바꾸면 공유 참조 때문에 원본도 바뀔 수 있다.
- 자식은 `defineProps()`로 입력을, `defineEmits()`로 발신 이벤트를 선언한다. 부모 템플릿은 `:my-msg`, `@update-name`처럼 kebab-case를 쓴다.
- `count="1"`은 문자열이고 `:count="1"`은 숫자다. `is-done="false"`도 문자열이므로 실제 `false`는 `:is-done="false"`로 넘긴다.
- 컴포넌트 이벤트는 직접 부모가 수신한다. 더 높은 조상에게 전달하려면 중간 컴포넌트가 다시 발신한다.
- 기본 컴포넌트 `v-model`은 **`modelValue` prop + `update:modelValue` 이벤트**다.

====
# Vue Router — 경로 매칭, 페이지 이동, 네비게이션 가드

## 1. SPA에서의 라우팅

**라우팅(Routing)**은 URL 경로를 화면에 표시할 컴포넌트에 연결하는 과정이다. **Vue Router**는 Vue의 공식 라우팅 라이브러리다. SPA에서 최초 HTML 문서를 유지하면서 URL과 화면을 함께 바꾼다. 각 화면에 URL이 생기면 링크 공유, 직접 접속, 브라우저 뒤로 가기로 해당 화면을 찾을 수 있다.

| 방식 | 화면 전환 흐름 |
| --- | --- |
| 서버 측 라우팅(SSR 예) | 브라우저 요청 → 서버가 URL에 맞는 HTML 응답 → 브라우저가 새 문서 로드 |
| 클라이언트 측 라우팅(CSR SPA 예) | 최초 HTML 로드 → 브라우저의 JavaScript가 경로를 매칭해 화면 갱신 → 필요할 때 서버에서 데이터 요청 |

## 2. 기본 라우팅

프로젝트 생성 시 `npm create vue@latest`의 기능 선택에서 **Router**를 Space로 선택한다. Home·About 예제까지 생성하려면 예시 코드 생략 질문에서 **No**를 선택한다.

| 위치 | 역할 |
| --- | --- |
| `src/router/index.js` | `createRouter()`로 라우터를 생성하고, `routes`에 경로와 컴포넌트를 연결한다. |
| `src/main.js` | `app.use(router)`로 Vue 앱에 라우터를 등록한 뒤 마운트한다. |
| `src/views/` | 라우트가 렌더링하는 페이지 단위 컴포넌트를 둔다. `HomeView.vue`처럼 이름을 `View`로 끝내면 역할을 구분하기 쉽다. |
| `App.vue` | 공통 레이아웃에 이동 링크인 `RouterLink`와 페이지 표시 위치인 `RouterView`를 둔다. |

```js
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'

export default createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'home', component: HomeView },
    {
      path: '/about',
      name: 'about',
      component: () => import('../views/AboutView.vue'),
    },
  ],
})
```

```vue
<!-- App.vue의 템플릿 -->
<nav>
  <RouterLink to="/">Home</RouterLink>
  <RouterLink to="/about">About</RouterLink>
</nav>

<RouterView />
```

- **동작 순서** · `routes`에 경로 등록 → `RouterLink`의 `to`로 이동 → 현재 경로와 매칭되는 컴포넌트를 `RouterView`에 표시. `RouterLink`는 실제 `<a>`를 렌더링하며 앱 내부 전환 시 전체 문서를 다시 로드하지 않는다.
- **활성 링크** · `router-link-active`는 현재 매칭된 라우트와 그 상위 라우트의 링크에, `router-link-exact-active`는 정확히 매칭된 링크에 적용된다.
- **HTML5 히스토리** · `createWebHistory()`는 `/about`처럼 `#` 없는 주소를 사용한다. 배포 서버에서 해당 경로로 직접 접속하거나 새로고침할 때도 Vue가 라우팅할 수 있도록, 앱 경로 요청에 `index.html`을 보내는 fallback이 필요하다. 이 설정이 없으면 서버에서 404가 날 수 있다.

## 3. 이름 기반·동적·중첩 라우트

### 이름 기반 라우트와 동적 경로

**Named Route**는 라우트에 `name`을 부여해 이동 대상을 지정하는 방식이다. 링크를 `<RouterLink :to="{ name: 'about' }">About</RouterLink>`처럼 작성하면 `path`를 바꿔도 이름이 같은 한 링크를 유지할 수 있다.

**동적 경로 매칭**은 URL의 일부를 매개변수로 둬 여러 주소를 같은 컴포넌트에 연결하는 방식이다. `/user/:id`는 `/user/1`과 `/user/100`을 같은 `UserView`로 연결한다. 이름 기반으로 이동할 때 `params`의 키는 경로에 선언한 이름과 일치해야 한다.

```vue
<RouterLink :to="{ name: 'user', params: { id: 100 } }">
  100번 사용자
</RouterLink>
```

`/user/100`에서 템플릿의 `$route.params.id` 또는 스크립트의 `useRoute().params.id`로 값 `'100'`을 읽을 수 있다.

### 중첩 라우트

**중첩 라우트**는 부모 레이아웃을 유지하면서 내부 영역의 화면을 URL에 따라 바꾸는 구조다. 부모 라우트의 **`children`**에 자식 경로를 등록하고, 부모 컴포넌트 내부에 **`<RouterView />`**를 배치한다.

```js
// routes 배열에 넣는 사용자 라우트
const userRoute = {
  path: '/user/:id',
  component: UserView,
  children: [
    { path: '', name: 'user', component: UserProfile },
    { path: 'profile', name: 'userProfile', component: UserProfile },
    { path: 'posts', name: 'userPosts', component: UserPosts },
  ],
}
```

- **상대 경로** · 자식의 `path: 'posts'`는 부모 경로에 이어져 `/user/:id/posts`가 된다. 부모가 받은 `:id`는 자식도 `route.params.id`로 읽을 수 있다.
- **기본 자식** · `path: ''`는 `/user/1`처럼 부모 경로에만 접근해도 프로필을 표시한다. 기본 자식까지 렌더링하려면 부모 레코드의 이름으로 이동하는 대신 기본 자식의 이름 `user`를 사용한다.
- **매개변수 유지** · 현재 `/user/1`에서 같은 사용자 아래의 `userPosts`로 이동하면, `id`를 생략한 링크도 현재 매개변수를 활용해 `/user/1/posts`로 이동할 수 있다.

## 4. 코드로 이동하기와 route·router 구분

| API | 얻는 값 | 사용 예 |
| --- | --- | --- |
| `useRoute()` | 현재 위치를 담는 **반응형 읽기 전용 객체** | `route.params.id`, `route.query.tab`, `route.name` |
| `useRouter()` | 라우팅 전체를 제어하는 **라우터 인스턴스** | `router.push()`, `router.replace()`, 가드 등록 |

컴포넌트의 `<script setup>`에서 호출해 객체를 얻는다. 경로 매개변수는 `params`, `?tab=info`와 같은 검색 문자열은 `query`에서 읽는다.

```js
import { useRouter } from 'vue-router'

const router = useRouter()

// 문자열 경로와 경로 객체도 전달할 수 있다.
const openUser = () => router.push({ name: 'user', params: { id: 1 } })
const openAbout = () => router.push({ name: 'about', query: { tab: 'info' } })
const goHome = () => router.replace({ name: 'home' })
```

| 이동 | 브라우저 기록 | 뒤로 가기 |
| --- | --- | --- |
| `router.push(to)`, 기본 `RouterLink` | 이동한 주소를 새 항목으로 추가 | 직전 주소로 돌아간다. |
| `router.replace(to)`, `<RouterLink replace>` | 현재 기록 항목을 이동한 주소로 교체 | 교체된 주소를 건너뛰고 그 앞 항목으로 돌아간다. |

## 5. 네비게이션 가드

**네비게이션 가드**는 라우트 이동의 특정 시점에 실행되는 함수다. 인증 확인, 특정 경로 진입 제어, 편집 중 이탈 확인 등에 사용한다. 콜백에서 **`to`는 이동할 위치**, **`from`은 떠나는 위치**다. 이동이 확정되기 전의 가드는 `false`를 반환해 취소하거나, `{ name: 'login' }`처럼 라우트 위치를 반환해 리다이렉트할 수 있다. 반환값을 생략하면 이동을 계속한다.

| 범위 | 가드 | 실행 시점과 역할 |
| --- | --- | --- |
| 전역 | `router.beforeEach()` | 모든 이동의 초기 확인. 로그인 상태 확인 등에 사용한다. |
| 전역 | `router.beforeResolve()` | 진입 가드와 비동기 라우트 컴포넌트 로딩 이후, 이동 확정 직전의 최종 확인. |
| 전역 | `router.afterEach()` | 성공한 이동이 확정된 뒤 화면 갱신 전에 후처리. 이동을 취소하거나 변경할 수 없다. |
| 라우트별 | `beforeEnter` | 라우트 설정 객체에 등록한다. 해당 라우트에 새로 진입할 때 실행된다. 같은 라우트의 매개변수나 쿼리만 바뀌면 실행되지 않는다. |
| 컴포넌트 | `onBeforeRouteLeave()` | 현재 컴포넌트를 떠나기 직전. 예를 들어 편집 확인에서 취소를 고르면 `false`를 반환한다. |
| 컴포넌트 | `onBeforeRouteUpdate()` | 같은 컴포넌트를 재사용하면서 라우트가 바뀌기 직전. 새 매개변수는 `to.params`에서 읽는다. |

**실행 순서** · 떠나는 컴포넌트 가드 → 전역 `beforeEach` → 재사용 컴포넌트의 업데이트 가드 → 새로 진입하는 라우트의 `beforeEnter` → 전역 `beforeResolve` → 이동 확정 → `afterEach` → 화면 갱신. 각 단계는 해당하는 컴포넌트나 라우트가 있을 때 실행된다.

```js
// router/index.js. isAuthenticated는 예시용 인증 상태다.
router.beforeEach((to) => {
  if (!isAuthenticated && to.name !== 'login') {
    return { name: 'login' }
  }
})
```

비로그인 상태의 이동을 로그인 페이지로 돌릴 때는 **`login` 경로에 대한 예외**를 둔다. 예외가 없으면 리다이렉트 자체도 다시 가드에 걸린다. 반대로 이미 로그인한 사용자의 로그인 화면 진입을 제어하려면, 로그인 라우트의 `beforeEnter`에서 로그인 상태일 때 `{ name: 'home' }`을 반환한다.

### 같은 컴포넌트에서 매개변수 갱신

`/user/1 → /user/100`은 같은 `UserView`를 재사용할 수 있다. 이때 `setup`이 다시 실행되지 않으므로 초기값을 복사한 `ref(route.params.id)`는 여전히 `'1'`이다.

| 작성 방식 | URL이 바뀌었을 때 |
| --- | --- |
| `ref(route.params.id)` | 초기값을 유지한다. 직접 관리하려면 `onBeforeRouteUpdate((to) => { userId.value = to.params.id })`처럼 갱신한다. |
| 템플릿에서 `{{ route.params.id }}` | 반응형 route를 직접 읽으므로 자동 갱신된다. |
| `computed(() => route.params.id)` | 스크립트에서 쓸 수 있는 파생 값이며 자동 갱신된다. |

## 6. 참고 — 라우트 지연 로딩

**지연 로딩(Lazy Loading)**은 해당 경로에 처음 진입할 때 컴포넌트 코드를 요청하는 방식이다. 라우트의 `component`에 `() => import('../views/AboutView.vue')`를 지정하면, 빌드에서 코드를 별도 청크로 분리할 수 있다. 초기 다운로드 용량을 줄이고, 첫 방문에 필요한 청크를 불러온다. 한 번 불러온 컴포넌트는 이후 이동에서 재사용된다.

## 시험 대비 핵심

- **`RouterLink`는 이동**, **`RouterView`는 렌더링 위치**다. `routes`의 `path`가 현재 URL과 컴포넌트를 연결한다.
- **`/user/:id`**는 같은 패턴의 URL을 하나의 컴포넌트에 매칭한다. 이름 기반 이동에서 `params.id`의 키는 `:id`와 일치해야 한다.
- 중첩 라우트는 **`children`과 부모의 `RouterView`**를 사용한다. 빈 자식 경로 `''`는 부모 URL의 기본 화면이다.
- **`useRoute()`는 현재 위치 읽기**, **`useRouter()`는 이동 제어**다. `push`는 기록을 추가하고 `replace`는 현재 기록을 교체한다.
- **`beforeEach`는 전역**, **`beforeEnter`는 특정 라우트 진입**, **`onBeforeRouteLeave`·`onBeforeRouteUpdate`는 컴포넌트 단위**다.
- 같은 컴포넌트를 재사용하면 `ref(route.params.id)`는 처음 복사한 값을 유지한다. 자동 반영하려면 `route.params.id`를 직접 읽거나 `computed`로 연결한다.

====
# Vue State Management — Pinia로 공유 상태 관리하기

## 1. 상태 관리와 단방향 데이터 흐름

**상태(State)**는 화면과 동작의 기준이 되는 데이터다. Vue 컴포넌트에서는 상태가 화면을 결정하고, 화면에서 발생한 이벤트가 상태를 바꾼다.

**State → View → Actions → State**

| 요소 | 역할 | 카운터 예시 |
| --- | --- | --- |
| State | 현재 값을 보관한다. | `count = ref(0)` |
| View | 상태에 따라 무엇을 표시할지 선언한다. | `{{ count }}` |
| Actions | 사용자 입력 등에 반응해 상태를 변경한다. | 클릭 시 `count.value++` |

버튼을 한 번 누르면 action이 `count`를 1로 바꾼다. Vue는 이 값을 참조하는 화면을 갱신한다. 화면의 숫자를 직접 고치는 코드는 필요 없다.

### 여러 컴포넌트가 같은 상태를 쓸 때

- **여러 곳에서 읽기** — 상태를 공통 조상으로 끌어올리고 `props`로 내려보낼 수 있다. 계층이 깊어지면 값을 쓰지 않는 중간 컴포넌트도 전달에 참여한다.
- **여러 곳에서 변경하기** — 자식은 `emit`으로 부모에게 변경을 요청한다. 멀리 떨어진 컴포넌트끼리 이벤트를 중계하거나 각자 가진 복사본을 동기화하면 변경 경로를 추적하기 어렵다.

**Pinia**는 Vue의 공식 상태 관리 라이브러리다. 공유할 상태와 변경 로직을 **스토어(store)**에 모은다. 같은 앱에서 같은 스토어를 사용하는 컴포넌트는 트리의 깊이와 관계없이 같은 인스턴스를 참조한다. 한 곳에서 값을 바꾸면 그 값에 의존하는 모든 화면에 반영된다.

## 2. Pinia 스토어의 구조

### 프로젝트 준비

`npm create vue@latest` 실행 후 기능 선택 화면에서 **Pinia**를 스페이스바로 체크하고 Enter로 확정한다. 예제 코드 생성을 건너뛰어도 `src/stores/counter.js` 예시는 남는다. 앱에는 `app.use(createPinia())`로 Pinia를 등록한다.

### Setup Store의 세 구성 요소

| 구성 요소 | Vue 문법 | 역할 | 컴포넌트에서 사용 |
| --- | --- | --- | --- |
| **state** | `ref()` | 공유할 반응형 원본 데이터 | `store.count` |
| **getters** | `computed()` | 상태에서 계산한 파생 값 | `store.doubleCount` |
| **actions** | 함수 | 상태 변경, 비동기 처리, API 호출 | `store.increment()` |

```js
// src/stores/counter.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const doubleCount = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  return { count, doubleCount, increment }
})
```

- **정의** — `defineStore()`의 첫 번째 인자는 앱 안에서 고유한 스토어 ID다. 두 번째 인자는 상태와 기능을 구성하는 함수다.
- **사용** — `defineStore()`는 스토어를 꺼내는 함수를 반환한다. 이름은 관례상 `use…Store`로 짓고, 컴포넌트에서 `useCounterStore()`를 호출해 인스턴스를 얻는다.
- **공개 범위** — Setup 함수가 `return`한 항목을 컴포넌트에서 쓸 수 있다. 반환하지 않은 내부 `ref`는 Pinia state로 등록되지 않아 DevTools 표시와 상태 저장 대상에서 빠진다. 공유할 state는 스토어에 미리 정의한다.

### 컴포넌트에서 읽고 변경하기

```vue
<script setup>
import { useCounterStore } from '@/stores/counter'
const store = useCounterStore()
</script>

<template>
  <p>{{ store.count }} / {{ store.doubleCount }}</p>
  <button @click="store.increment()">1 증가</button>
</template>
```

초기 출력은 `0 / 0`이다. 한 번 클릭하면 `1 / 2`가 된다. **getter는 속성처럼 읽고 action은 함수로 호출한다.** `store.count++`로 직접 수정할 수도 있다. 여러 화면에서 같은 변경 규칙을 쓰거나 API 응답을 상태에 반영할 때는 action에 모으면 관리하기 쉽다.

확인 위치 · Vue DevTools → Pinia → `counter` → state와 getters

## 3. 구조 분해와 반응성

`const { count } = store`로 숫자를 꺼내면 그 시점의 값만 남는다. 이후 `store.count`가 바뀌어도 지역 변수 `count`는 따라가지 않는다. **state와 getter를 구조 분해할 때는 `storeToRefs()`**로 원본과 연결된 ref를 얻는다.

```js
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()
const { count, doubleCount } = storeToRefs(store)
const { increment } = store  // action은 직접 구조 분해 가능

increment()
console.log(count.value, doubleCount.value)  // 초기값이 0이었다면 1, 2
```

| 구분 | 스토어에서 직접 접근 | `storeToRefs(store)`로 분리 |
| --- | --- | --- |
| 스크립트 | `store.count++` | `count.value++` |
| 템플릿 | `{{ store.count }}` | `{{ count }}` |
| 장점 | 여러 스토어를 써도 출처가 명확하다. | 같은 값을 반복해서 쓸 때 짧다. |
| 주의점 | Pinia가 ref를 풀어 주므로 `.value`를 붙이지 않는다. | 스크립트에서는 ref에 `.value`가 필요하다. 이름이 겹치면 별칭을 쓴다. |

**두 방식 모두 반응성을 유지한다.** 스토어 정의 내부의 `count`도 직접 만든 ref이므로 `count.value`로 다룬다.

## 4. Todo CRUD와 완료 개수

### 상태와 컴포넌트 분담

| 위치 | 담당 |
| --- | --- |
| `App` | 완료 개수 표시, `TodoList`와 `TodoForm` 배치 |
| `TodoList` | 공유 목록을 읽고 항목별로 `TodoListItem` 생성 |
| `TodoListItem` | 개별 항목을 props로 받아 표시하고 ID로 수정·삭제 요청 |
| `TodoForm` | 입력 중인 문자열을 로컬에서 관리하고 제출 시 추가 요청 |

**공유할 원본은 `todos` 배열 하나다.** 각 항목은 식별자 `id`, 내용 `text`, 완료 여부 `isDone`을 가진다. 완료 개수는 배열에서 계산할 수 있으므로 getter로 둔다.

```js
// src/stores/todo.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useTodoStore = defineStore('todo', () => {
  const todos = ref([{ id: 1, text: 'Vue 공부', isDone: false }])

  function addTodo(text) {
    todos.value.push({ id: Date.now(), text, isDone: false })
  }

  function deleteTodo(id) {
    todos.value = todos.value.filter(todo => todo.id !== id)
  }

  function updateTodo(id) {
    todos.value = todos.value.map(todo =>
      todo.id === id ? { ...todo, isDone: !todo.isDone } : todo
    )
  }

  const doneTodosCount = computed(() =>
    todos.value.filter(todo => todo.isDone).length
  )

  return { todos, addTodo, deleteTodo, updateTodo, doneTodosCount }
})
```

`Date.now()`는 현재 시각을 밀리초 단위 숫자로 반환한다. 단순 증가 변수가 새로고침 때 0부터 다시 시작해 저장된 ID와 겹치는 문제를 줄인다.

### 조회 · 목록은 스토어에서, 한 항목은 props로

각 컴포넌트의 `<script setup>`에서 `@/stores/todo`의 `useTodoStore`를 가져와 `const store = useTodoStore()`로 사용한다.

```html
<!-- TodoList.vue -->
<TodoListItem
  v-for="todo in store.todos"
  :key="todo.id"
  :todo="todo"
/>
```

`:key`는 Vue가 반복 항목을 구별하는 기준이다. `:todo`는 실제 객체를 자식에게 전달한다. 자식은 `defineProps({ todo: Object })`로 받는다.

### 생성 · 입력 검증 → 추가 → 초기화

```vue
<script setup>
import { ref } from 'vue'
import { useTodoStore } from '@/stores/todo'

const store = useTodoStore()
const todoText = ref('')

function createTodo() {
  if (todoText.value.trim() === '') return
  store.addTodo(todoText.value)
  todoText.value = ''
}
</script>

<template>
  <form @submit.prevent="createTodo">
    <input v-model="todoText">
    <button type="submit">추가</button>
  </form>
</template>
```

- `@submit.prevent`는 폼의 기본 제출 동작을 막는다. `createTodo()`로 감싸면 action 호출 전에는 공백 입력을 검사하고, 호출 후에는 입력값을 비울 수 있다.
- `v-model`은 입력란과 로컬 상태를 양방향으로 연결한다. `todoText.value = ''`만으로 입력란도 비워진다.

### 삭제와 수정 · ID로 대상 선택

```html
<!-- TodoListItem.vue의 템플릿 -->
<input type="checkbox" :id="'todo-' + todo.id"
       :checked="todo.isDone" @change="store.updateTodo(todo.id)">
<label :for="'todo-' + todo.id" :class="{ 'is-done': todo.isDone }">
  {{ todo.text }}
</label>
<button @click="store.deleteTodo(todo.id)">삭제</button>
```

- 체크박스의 `id`와 라벨의 `for`를 일치시키면 글자를 눌러도 해당 항목이 선택된다.
- **표시**는 `:checked`가 담당한다. **변경**은 `@change` → `updateTodo(id)` → `isDone` 반전 순서로 처리한다.
- `todo`는 읽기 전용 props로 전달된 객체다. `v-model="todo.isDone"`은 중첩 속성을 통해 스토어 원본까지 직접 바꿀 수 있다. 변경 경로를 action으로 통일하려면 표시와 이벤트를 분리한다.
- 완료된 항목에만 `is-done` 클래스가 붙는다. `.is-done { text-decoration: line-through }`로 취소선을 표시한다.

### 배열을 직접 변경할지, 새로 만들지 선택하기

| 작업 | 기존 배열 유지 | 새 배열을 만들어 재할당 |
| --- | --- | --- |
| 삭제 | `findIndex()`로 위치를 찾고 `splice(i, 1)`로 한 건 제거 | `filter()`로 대상 ID와 다른 항목만 남김 |
| 수정 | `forEach()`로 순회하며 일치하는 객체의 속성을 변경 | `map()`으로 순회하며 일치하는 항목만 새 객체로 교체 |

```js
// 기존 배열을 유지하는 방식. 앞의 두 action을 각각 대체한다.
function deleteTodo(id) {
  const i = todos.value.findIndex(todo => todo.id === id)
  if (i !== -1) todos.value.splice(i, 1)
}

function updateTodo(id) {
  todos.value.forEach(todo => {
    if (todo.id === id) todo.isDone = !todo.isDone
  })
}
```

**구현 시 주의** · `findIndex()`는 대상을 찾지 못하면 `-1`을 반환한다. 그대로 `splice(-1, 1)`을 실행하면 마지막 항목이 삭제되므로 위 코드에 검사 조건을 추가했다.

`filter()`와 `map()`은 반환 배열을 `todos.value`에 다시 대입한다. `{ ...todo, isDone: !todo.isDone }`은 기존 필드를 복사한 뒤 완료 여부만 덮어쓴다. 나머지 항목은 기존 객체를 그대로 반환한다.

### 완료 개수 · getter가 필요한 이유

`App.vue`에서 `{{ store.doneTodosCount }}`를 표시한다. 계산식은 **완료 항목만 선택한 배열의 길이**다. 미완료 두 건 중 한 건을 체크하면 개수가 0에서 1로 바뀌고, 그 항목을 삭제하면 다시 0이 된다. 추가·수정·삭제 함수마다 별도의 카운터를 조정할 필요가 없다.

## 5. Local Storage와 상태 복원

**Local Storage**는 브라우저에 키와 값의 쌍을 저장하는 공간이다. 새로고침이나 브라우저 재실행 후에도 데이터가 남는다. 같은 출처의 여러 탭에서 접근할 수 있으며, 쿠키와 달리 요청마다 서버에 자동 전송되지 않는다.

- 활용 예 · 언어, 다크 모드, 캐시, 할 일 목록
- **주의** · 같은 출처에서 실행되는 JavaScript가 읽을 수 있으므로 비밀번호 등 민감한 정보는 저장하지 않는다.

### pinia-plugin-persistedstate 설정

Pinia의 기본 상태는 메모리에 있어 새로고침하면 초기화된다. **플러그인**은 스토어에 기능을 추가하는 모듈이다. `pinia-plugin-persistedstate`는 브라우저 저장소에 상태를 기록하고 스토어 생성 시 복원한다. 저장소로 Local Storage나 Session Storage를 사용할 수 있다.

1. `npm i pinia-plugin-persistedstate`로 설치한다.
2. `main.js`에서 Pinia 인스턴스에 플러그인을 연결한 뒤 **같은 인스턴스**를 앱에 등록한다.
3. 저장할 Setup Store의 `defineStore()` **세 번째 인자**에 `{ persist: true }`를 전달한다.

```js
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'
import App from './App.vue'

const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
createApp(App).use(pinia).mount('#app')
```

Todo 스토어의 마지막 부분은 다음과 같이 바뀐다.

```js
  return { todos, addTodo, deleteTodo, updateTodo, doneTodosCount }
}, { persist: true })
```

### 저장과 복원 순서

1. **변경** — action 실행 등으로 `todos`가 바뀐다.
2. **저장** — 플러그인이 저장 대상 state를 JSON 문자열로 변환한다. 기본 설정에서는 Local Storage의 `todo` 키에 기록한다.
3. **새로고침** — 메모리의 상태가 초기화되고 스토어가 다시 생성된다.
4. **복원** — 플러그인이 저장값을 읽어 `todos`를 채운다. 목록과 완료 개수가 복원된 상태에 맞춰 표시된다.

확인 위치 · 브라우저 개발자 도구 → Application → Local Storage → 현재 출처 → `todo`

## 6. 참고 — Pinia를 쓰는 시점

| 상태를 사용하는 범위 | 적합한 관리 방식 | 예시 |
| --- | --- | --- |
| 한 컴포넌트 내부 | 로컬 `ref` | 제출 전 입력값 `todoText` |
| 가까운 부모·자식 | 아래로 `props`, 위로 `emit` | 목록에서 항목 하나 전달 |
| 떨어진 여러 컴포넌트가 함께 조회·변경 | Pinia store | 할 일 목록, 완료 개수, 수정·삭제 로직 |

단순한 앱에서는 스토어를 구성하는 비용이 더 클 수 있다. 중대형 SPA에서 같은 데이터를 전달하는 단계가 길어지거나 여러 화면의 변경 규칙을 통일해야 할 때 Pinia가 유용하다. **상태마다 공유 범위를 판단해 세 방식을 함께 사용한다.**

## 시험 대비 핵심

- **단방향 흐름**은 State → View → Actions → State다. Pinia는 공유 상태와 변경 로직을 한곳에 모은다.
- **Setup Store**에서 `ref`는 state, `computed`는 getter, 함수는 action이다. 외부에서 쓸 항목은 반환한다.
- **반응성**은 `store.count`로 직접 읽거나 `storeToRefs()`로 유지한다. 꺼낸 ref에는 스크립트에서 `.value`를 붙인다. action은 직접 구조 분해할 수 있다.
- **객체 props**의 중첩 속성을 바꾸면 원본도 바뀔 수 있다. 체크 상태는 `:checked`로 표시하고 변경은 `@change`에서 action에 맡긴다.
- **배열 변경**에서 `splice`는 원본을 수정한다. `filter`와 `map`은 새 배열을 반환하므로 결과를 재할당한다.
- **파생 값**인 완료 개수는 `computed(() => todos.value.filter(t => t.isDone).length)`로 계산한다.
- **새로고침 후 복원**에는 플러그인 등록과 스토어별 `persist: true` 설정이 필요하다. 저장한 state를 읽어 화면과 getter를 다시 구성한다.

====
# Vue with DRF 01 — CORS와 게시글 조회·생성

## 1. Vue와 DRF의 역할

**Vue**는 사용자의 입력과 화면 표시를 담당하고, **DRF(Django REST Framework)**는 데이터 조회·검증·저장을 처리하는 API 서버를 구성한다. 두 프로젝트는 HTTP 요청과 JSON 응답으로 데이터를 주고받는다.

게시글 목록이 나타나는 순서는 다음과 같다.

1. `ArticleView`가 마운트되면 Pinia의 `getArticles()`를 호출한다.
2. action이 Axios로 DRF 서버에 GET 요청을 보낸다.
3. DRF가 ORM으로 게시글을 조회하고 Serializer를 거쳐 JSON으로 응답한다.
4. 브라우저가 CORS 응답 헤더를 검사한다.
5. 읽기가 허용되면 `res.data`를 스토어의 `articles`에 저장한다.
6. 목록 컴포넌트가 `v-for`와 props로 게시글을 표시한다.

| 구분 | 주소 예시 | 역할 |
| --- | --- | --- |
| Vue 개발 서버 | `http://localhost:5173` | 컴포넌트와 라우팅으로 화면 제공 |
| DRF 개발 서버 | `http://127.0.0.1:8000` | API 요청 처리와 DB 접근 |

## 2. 프로젝트 구성과 API

### DRF 프로젝트

`django-pjt`의 패키지는 `requirements.txt`에 정의되어 있다. 프로젝트 전용 가상환경을 활성화한 뒤 의존성을 설치하고 DB를 준비한다.

```shell
python -m venv venv
# Git Bash
source venv/Scripts/activate
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py loaddata articles.json
python manage.py runserver
```

**Article**의 주요 필드는 다음과 같다.

| 필드 | 정의 | 의미 |
| --- | --- | --- |
| `title` | `CharField(max_length=100)` | 최대 100자의 제목 |
| `content` | `TextField()` | 본문 |
| `created_at` | `DateTimeField(auto_now_add=True)` | 생성 시각 |
| `updated_at` | `DateTimeField(auto_now=True)` | 저장 시 갱신되는 시각 |

`accounts.User`는 `AbstractUser`를 상속한다. 사용자 관계 필드와 인증·권한 설정은 이후 인증 단계에서 연결하며, 현재 조회·생성 흐름에는 활성화하지 않는다.

### URL과 Serializer

프로젝트 URL의 `api/v1/`에 앱 URL을 연결한다.

| 요청 | API 경로 | 처리 |
| --- | --- | --- |
| GET | `/api/v1/articles/` | 전체 게시글 조회 |
| GET | `/api/v1/articles/<article_pk>/` | 단일 게시글 조회 |
| POST | `/api/v1/articles/` | 게시글 생성 |

- **ArticleListSerializer**는 `id`, `title`, `content`를 응답한다.
- **ArticleSerializer**는 `fields = '__all__'`로 상세 필드를 응답하고 생성 입력을 검증한다.
- 목록은 여러 객체이므로 `many=True`를 지정한다. 단일 객체 조회에는 지정하지 않는다.

핵심 뷰의 처리 흐름은 다음과 같다.

```python
@api_view(['GET', 'POST'])
def article_list(request):
    if request.method == 'GET':
        articles = get_list_or_404(Article)
        serializer = ArticleListSerializer(articles, many=True)
        return Response(serializer.data)

    elif request.method == 'POST':
        serializer = ArticleSerializer(data=request.data)
        if serializer.is_valid(raise_exception=True):
            serializer.save()
            return Response(
                serializer.data,
                status=status.HTTP_201_CREATED,
            )

@api_view(['GET'])
def article_detail(request, article_pk):
    article = get_object_or_404(Article, pk=article_pk)
    serializer = ArticleSerializer(article)
    return Response(serializer.data)
```

`get_list_or_404()`와 `get_object_or_404()`는 조회 대상이 없으면 404로 처리한다. `is_valid(raise_exception=True)`는 입력이 유효하지 않으면 400 응답을 만든다. 생성에 성공하면 저장된 데이터와 **201 Created**를 반환한다.

### Vue 프로젝트

`vue-pjt`에는 Router, Pinia와 `pinia-plugin-persistedstate`가 구성되어 있다. Axios는 추가 설치한다.

```shell
npm install
npm install axios
npm run dev
```

컴포넌트 연결은 **App → RouterView → ArticleView → ArticleList → ArticleListItem**이다. 상세 화면은 `DetailView`, 작성 화면은 `CreateView`가 담당한다.

| 화면 | Vue 경로 | route 이름 |
| --- | --- | --- |
| 목록 | `/` | `ArticleView` |
| 상세 | `/articles/:id` | `DetailView` |
| 작성 | `/create` | `CreateView` |

**Vue 경로는 화면을 선택하고, DRF API 경로는 데이터를 요청한다.** 상세 화면의 `/articles/1`과 API의 `/api/v1/articles/1/`을 구분한다.

## 3. 메인 페이지와 목록 요청

### Pinia action에서 Axios 호출

**Axios**는 Promise 기반 HTTP 클라이언트 라이브러리다. `.then()`에서 성공 응답을 처리하고 `.catch()`에서 오류를 처리한다.

```js
// src/stores/articles.js
import { ref } from 'vue'
import { defineStore } from 'pinia'
import axios from 'axios'

export const useArticleStore = defineStore('article', () => {
  const articles = ref([])
  const API_URL = 'http://127.0.0.1:8000'

  const getArticles = function () {
    axios({
      method: 'get',
      url: `${API_URL}/api/v1/articles/`,
    })
      .then(res => {
        articles.value = res.data
      })
      .catch(err => console.log(err))
  }

  return { articles, API_URL, getArticles }
}, { persist: true })
```

- `res`는 상태 코드·헤더·본문 등을 담은 응답 객체다. **`res.data`가 게시글 배열**이다.
- 스토어 내부의 `articles`는 ref이므로 `articles.value = res.data`로 갱신한다.
- `persist: true`와 등록된 플러그인이 목록을 Local Storage에 저장한다.
- 새로고침 직후 저장된 목록이 먼저 보일 수 있다. 이후 GET 요청이 끝나면 서버에서 받은 최신 목록으로 교체된다. 데이터의 기준은 서버다.

### 마운트 시 조회하고 목록 렌더링

```js
// ArticleView.vue의 <script setup>
import { onMounted } from 'vue'
import { useArticleStore } from '@/stores/articles'

const store = useArticleStore()
onMounted(() => {
  store.getArticles()
})
```

`ArticleList`에서도 같은 스토어를 얻은 뒤 반복 출력한다.

```html
<ArticleListItem
  v-for="article in store.articles"
  :key="article.id"
  :article="article"
/>
```

`ArticleListItem`은 `defineProps({ article: Object })`로 개별 게시글을 받는다. ID·제목·본문은 각각 `article.id`, `article.title`, `article.content`로 읽는다. 앱의 메뉴에는 `<RouterLink :to="{ name: 'ArticleView' }">Articles</RouterLink>`를 배치한다.

## 4. SOP와 CORS

### 동일 출처 정책과 Origin

**SOP(Same-Origin Policy, 동일 출처 정책)**는 한 출처에서 실행한 문서나 스크립트가 다른 출처의 리소스와 상호작용하는 것을 제한하는 브라우저 보안 정책이다. 다른 사이트의 스크립트가 사용자의 데이터를 임의로 읽는 위험을 줄인다.

**Origin(출처)**은 URL의 **프로토콜·호스트·포트** 조합이다. 세 요소가 모두 같아야 동일 출처다. 경로는 출처 비교에 포함하지 않는다.

기준 URL · `http://localhost:3000/articles/3/`

| 비교 URL | 동일 출처 여부 | 이유 |
| --- | --- | --- |
| `http://localhost:3000/articles/` | 같음 | 경로만 다름 |
| `http://localhost:3000/comments/3/` | 같음 | 경로만 다름 |
| `https://localhost:3000/articles/3/` | 다름 | 프로토콜이 다름 |
| `http://localhost:80/articles/3/` | 다름 | 포트가 다름 |
| `http://yahua:3000/articles/3/` | 다름 | 호스트가 다름 |

`localhost:5173`의 Vue와 `127.0.0.1:8000`의 DRF도 서로 다른 출처다.

### 서버가 200을 반환했는데도 Axios가 실패하는 이유

단순 GET 요청은 서버까지 도착하고 서버가 정상 응답할 수 있다. 하지만 **브라우저가 JavaScript에 응답을 전달하는 단계**에서 읽기를 차단할 수 있다. 서버 로그의 `200 OK`만으로 Vue에서 데이터를 사용할 수 있다고 판단하면 안 된다.

브라우저의 JavaScript 요청에는 CORS 검사가 적용된다. Postman 요청이나 주소창에서 직접 페이지를 여는 방식은 이 요청과 조건이 달라, 그곳에서 조회가 성공해도 Vue에서의 성공을 보장하지 않는다.

### CORS의 동작

**CORS(Cross-Origin Resource Sharing, 교차 출처 리소스 공유)**는 서버가 응답 헤더로 허용 출처를 알리고, 브라우저가 이를 확인해 다른 출처의 응답 읽기를 허용하는 체계다.

1. 프런트엔드가 다른 출처의 서버로 요청한다.
2. 서버는 응답에 `Access-Control-Allow-Origin` 등 CORS 헤더를 붙인다.
3. 브라우저는 허용 출처와 현재 프런트엔드 출처를 비교한다.
4. 조건을 만족하면 JavaScript가 응답을 읽을 수 있다.

**허용 정책은 서버에 설정하고, 검사는 브라우저가 수행한다.**

## 5. Django의 CORS 설정

`django-cors-headers`는 응답에 CORS 헤더를 추가하는 라이브러리다. 제공된 의존성 목록에 포함되어 있으며, 별도 설치 명령은 `pip install django-cors-headers`다.

```python
# settings.py — 기존 항목에 추가
INSTALLED_APPS = [
    # 기존 앱들
    'corsheaders',
]

MIDDLEWARE = [
    # 기존 미들웨어들
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    # 나머지 미들웨어들
]

CORS_ALLOWED_ORIGINS = [
    'http://127.0.0.1:5173',
    'http://localhost:5173',
]
```

- `CorsMiddleware`는 **CommonMiddleware보다 위에** 배치한다. 응답이 나가기 전에 필요한 헤더를 붙일 수 있어야 한다.
- 허용 목록에는 Vue 주소의 **프로토콜·호스트·포트**를 정확히 등록한다.
- Vue 서버를 중복 실행하면 포트가 `5174` 등으로 바뀔 수 있다. CORS 오류가 다시 발생하면 주소창의 실제 출처와 설정을 먼저 비교한다.
- 개발자 도구의 **Network → Fetch/XHR → 요청 → Headers**에서 응답의 `Access-Control-Allow-Origin`을 확인한다.

## 6. 단일 게시글 조회

목록의 링크는 route 이름과 ID를 함께 전달한다.

```html
<RouterLink :to="{ name: 'DetailView', params: { id: article.id } }">
  DETAIL
</RouterLink>
```

`DetailView`는 `useRoute()`로 현재 경로의 ID를 읽고 단일 조회 API를 호출한다.

```vue
<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useArticleStore } from '@/stores/articles'

const store = useArticleStore()
const route = useRoute()
const article = ref(null)

onMounted(() => {
  axios({
    method: 'get',
    url: `${store.API_URL}/api/v1/articles/${route.params.id}/`,
  })
    .then(res => {
      article.value = res.data
    })
    .catch(err => console.log(err))
})
</script>

<template>
  <div v-if="article">
    <p>{{ article.id }}</p>
    <h2>{{ article.title }}</h2>
    <p>{{ article.content }}</p>
    <p>{{ article.created_at }}</p>
    <p>{{ article.updated_at }}</p>
  </div>
</template>
```

요청은 비동기로 처리되므로 첫 렌더링 시 `article`은 `null`이다. **`v-if="article"`로 응답 전 속성 접근을 막고**, 응답 객체가 들어온 뒤 상세 영역을 렌더링한다.

## 7. 게시글 생성

### 입력 바인딩과 제출

목록 화면에 `CreateView`로 향하는 RouterLink를 배치한다. 작성 폼은 `v-model.trim`으로 제목과 본문을 연결하고, `@submit.prevent`로 기본 폼 제출을 막는다.

```html
<form @submit.prevent="createArticle">
  <label for="title">제목</label>
  <input id="title" v-model.trim="title">
  <label for="content">내용</label>
  <textarea id="content" v-model.trim="content"></textarea>
  <button type="submit">작성</button>
</form>
```

`trim` 수정자는 입력값 양 끝의 공백을 제거한다.

```js
// CreateView.vue의 <script setup>
import { ref } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'
import { useArticleStore } from '@/stores/articles'

const title = ref(null)
const content = ref(null)
const store = useArticleStore()
const router = useRouter()

const createArticle = function () {
  axios({
    method: 'post',
    url: `${store.API_URL}/api/v1/articles/`,
    data: {
      title: title.value,
      content: content.value,
    },
  })
    .then(() => {
      router.push({ name: 'ArticleView' })
    })
    .catch(err => console.log(err.response.data))
}
```

- Axios의 **`data`**에 요청 본문을 담는다. 스크립트에서 ref 값을 전달할 때는 `.value`가 필요하다.
- 서버 검증과 저장이 성공한 뒤 목록으로 이동한다. 목록 화면이 마운트되면서 GET을 다시 보내 새 게시글까지 가져온다.
- 빈 제목 등으로 검증이 실패하면 서버가 400과 필드별 오류를 응답한다. `err.response.data`로 오류 내용을 확인할 수 있다.
- **`useRoute()`는 현재 경로 정보**, **`useRouter()`는 `push()` 등 이동 기능**을 제공한다.

### Preflight 요청

**Preflight(사전 요청)**는 브라우저가 실제 요청 전에 서버에 허용 여부를 확인하는 `OPTIONS` 요청이다. JSON을 보내는 POST에서는 다음 순서로 진행된다.

1. 브라우저가 `OPTIONS /api/v1/articles/`로 POST와 JSON 전송의 허용 여부를 확인한다.
2. `django-cors-headers`가 허용 출처·메서드·헤더 등의 응답을 처리한다.
3. 허용 조건을 만족하면 실제 POST와 게시글 데이터를 보낸다.
4. DRF 뷰가 데이터를 저장하고 `201 Created`와 CORS 헤더를 반환한다.

Network 탭에 **OPTIONS → POST**가 보이는 것은 이 흐름 때문이다. 단순 GET은 사전 요청 없이 전송되더라도 응답에 대한 CORS 검사는 받는다.

## 시험 대비 핵심

- **Origin**은 프로토콜·호스트·포트의 조합이다. 경로가 달라도 세 요소가 같으면 동일 출처다.
- **SOP**는 교차 출처 상호작용을 제한하는 브라우저 보안 정책이다. **CORS**는 서버의 허용 정보를 바탕으로 다른 출처의 응답 읽기를 허용한다.
- 서버의 **200 응답과 브라우저의 응답 읽기 허용은 별개**다. CORS 오류는 서버 설정과 응답 헤더를 확인한다.
- **목록 흐름**은 마운트 → Pinia action → Axios GET → DRF JSON → `articles.value = res.data` → `v-for`·props 렌더링이다.
- **상세 조회**는 `route.params.id`로 API를 요청한다. 초기값이 `null`이면 `v-if`로 응답 전 접근을 막는다.
- **생성**은 `v-model.trim` → `@submit.prevent` → Axios POST의 `data` → Serializer 검증·저장 → 201 → 목록 이동·재조회 순서다.
- JSON POST는 **OPTIONS 사전 요청 후 실제 POST**를 전송한다. 단순 GET도 응답을 읽으려면 CORS 조건을 만족해야 한다.

====
# 12.09 Vue with DRF 02 — Auth with DRF

## 1. 인증과 권한의 처리 순서

**인증(Authentication)**은 요청의 자격 증명으로 사용자를 식별하는 과정이다. **권한(Permission)**은 식별된 사용자가 해당 요청을 수행할 수 있는지 판단하는 규칙이다.

**요청 → 인증 → 권한 검사 → view 실행 → 응답**

- 인증 단계는 사용자와 토큰 등 자격 증명을 요청에 연결한다.
- 토큰이 없으면 익명 사용자로 진행할 수 있다. 익명 사용자의 접근 허용 여부는 권한 규칙이 결정한다.
- 유효하지 않은 토큰을 보내면 인증 단계에서 실패한다.
- 서버는 사용자 검증·토큰 발급·권한 검사를 맡는다. Vue는 입력 폼·토큰 보관·요청 헤더 구성을 맡는다.

### 401과 403

| 요청 상태 | 검사 규칙 | 결과 |
| --- | --- | --- |
| 토큰 없음 | `IsAuthenticated` | 401 Unauthorized |
| 잘못되었거나 삭제된 토큰 | TokenAuthentication | 401, Invalid token |
| 유효한 일반 사용자 토큰 | `IsAdminUser` | 403 Forbidden |
| 유효한 사용자 토큰 | `IsAuthenticated` | view 실행 |

**401**은 유효한 인증 자격 증명이 필요한 상태다. **403**은 인증된 사용자가 요청 권한을 갖지 못한 경우에 해당한다. 위 표는 TokenAuthentication을 사용하는 구성 기준이다. SessionAuthentication에서는 미인증 요청 거부도 403으로 나타날 수 있다.

## 2. 인증 방식과 설정

| 인증 클래스 | 동작 |
| --- | --- |
| `BasicAuthentication` | 매 요청의 Authorization 헤더에 사용자 이름과 비밀번호를 Base64로 인코딩해 전달 |
| `TokenAuthentication` | 로그인으로 발급받은 토큰을 요청 헤더에 전달 |
| `SessionAuthentication` | Django 세션과 브라우저의 sessionid 쿠키로 사용자 식별 |
| `RemoteUserAuthentication` | 외부 웹 서버 등이 처리한 인증 결과와 사용자 이름을 신뢰 |

기본 인증 클래스는 SessionAuthentication과 BasicAuthentication이다. 토큰 방식으로 바꾸려면 인증 클래스 설정, 앱 등록, 마이그레이션을 진행한다.

```python
# settings.py
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',
    ],
    'DEFAULT_PERMISSION_CLASSES': [
        'rest_framework.permissions.AllowAny',
    ],
}
```

기존 `INSTALLED_APPS`에 `'rest_framework.authtoken'`을 추가하고 `python manage.py migrate`를 실행한다. 토큰은 DB의 `authtoken_token` 테이블에서 사용자와 연결되어 관리된다.

### 전역 설정과 view별 설정

| 범위 | 인증 설정 | 권한 설정 |
| --- | --- | --- |
| 프로젝트 기본값 | `DEFAULT_AUTHENTICATION_CLASSES` | `DEFAULT_PERMISSION_CLASSES` |
| 개별 함수형 view | `@authentication_classes([...])` | `@permission_classes([...])` |

개별 view에 지정하면 그 view의 기본 정책을 재정의한다. 데코레이터는 `@api_view` 아래에 배치한다.

## 3. dj-rest-auth와 토큰 발급

**dj-rest-auth**는 Django 인증 시스템을 기반으로 로그인·로그아웃·회원가입·비밀번호 변경 등의 기능을 API 엔드포인트로 제공한다.

### 구성 순서

1. `dj-rest-auth`를 설치하고 기존 `INSTALLED_APPS`에 `'dj_rest_auth'`를 추가한다.
2. 회원가입에는 `dj-rest-auth[with-social]`과 django-allauth 관련 구성을 추가한다.
3. 기존 앱 목록에 `django.contrib.sites`, `allauth`, `allauth.account`, `allauth.socialaccount`, `dj_rest_auth.registration`을 등록한다.
4. `SITE_ID = 1`을 지정하고 `allauth.account.middleware.AccountMiddleware`를 미들웨어에 추가한다.
5. 인증 URL을 연결한 뒤 migrate를 실행한다.

`SITE_ID`는 DB의 Site 테이블에서 사용할 사이트 레코드의 ID다.

```python
# 프로젝트 urls.py의 urlpatterns에 추가
path('accounts/', include('dj_rest_auth.urls')),
path('accounts/signup/', include('dj_rest_auth.registration.urls')),
```

| 요청 | 목적 | 주요 입력 |
| --- | --- | --- |
| POST `/accounts/signup/` | 회원가입 | `username`, `password1`, `password2` |
| POST `/accounts/login/` | 로그인과 토큰 발급 | `username`, `password` |
| POST `/accounts/logout/` | 로그아웃과 토큰 삭제 | Authorization 헤더 |

로그인 성공 응답의 **`key`**가 인증 토큰이다. 이후 인증이 필요한 요청마다 헤더에 포함한다.

```http
Authorization: Token <발급받은 토큰>
```

**Token과 토큰 값 사이의 공백이 필요하다.** 헤더가 인식되지 않으면 토큰을 보내지 않은 요청처럼 처리될 수 있다.

DRF 기본 토큰에는 자동 만료 기간이 없다. 로그아웃으로 서버 DB의 토큰을 삭제하면 기존 토큰은 무효가 된다. 토큰은 비밀번호처럼 취급하며 실제 서비스에서는 HTTPS로 전송한다.

## 4. 권한 클래스 비교

| 권한 클래스 | 허용 기준 |
| --- | --- |
| `AllowAny` | 인증 여부와 관계없이 접근 허용 |
| `IsAuthenticated` | 인증된 사용자만 허용 |
| `IsAdminUser` | `request.user.is_staff == True`인 사용자만 허용 |
| `IsAuthenticatedOrReadOnly` | GET·HEAD·OPTIONS는 공개, 그 외 메서드는 인증 필요 |

`IsAuthenticated`는 작성자와 현재 사용자가 같은지까지 검사하는 규칙은 아니다. 권한 클래스가 확인하는 조건을 구분해 기억한다.

```python
from rest_framework.decorators import api_view, permission_classes
from rest_framework.permissions import IsAuthenticated

@api_view(['GET', 'POST'])
@permission_classes([IsAuthenticated])
def article_list(request):
    # 인증된 사용자에 대해 조회·생성 처리
    pass
```

이 설정은 **GET과 POST 모두**에 적용된다. 상세 조회 view에 별도 권한 설정이 없고 기본값이 AllowAny라면 상세 조회는 공개 상태다. 토큰 필요 여부는 서버 view의 권한 설정에 따라 달라진다.

## 5. 게시글 작성자를 인증 사용자와 연결하기

```python
# articles/models.py의 Article 필드
user = models.ForeignKey(
    settings.AUTH_USER_MODEL,
    on_delete=models.CASCADE,
)
```

사용자는 여러 게시글을 가질 수 있다. 작성자가 삭제되면 `CASCADE`에 따라 해당 게시글도 삭제된다.

Serializer의 `user`는 읽기 전용으로 둔다. 클라이언트가 작성자를 입력하는 대신 서버가 현재 인증 사용자로 지정한다.

```python
class ArticleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Article
        fields = '__all__'
        read_only_fields = ('user',)
```

```python
# 인증·권한 검사를 통과한 article_list의 POST 분기
serializer = ArticleSerializer(data=request.data)
if serializer.is_valid(raise_exception=True):
    serializer.save(user=request.user)
    return Response(serializer.data, status=status.HTTP_201_CREATED)
```

**본문의 title·content + 서버가 확인한 request.user → 게시글 저장** 순서다. 익명 사용자는 Article.user에 저장할 User 인스턴스가 아니므로, 권한 설정 없이 익명 생성 요청을 허용하면 저장 중 오류가 발생할 수 있다.

### 데이터 구조 변경 시 주의

- 기존 게시글에 필수 user 필드를 추가하면 이전 행에 작성자가 없어 마이그레이션 시 기본값 문제가 생긴다. 학습용 초기화는 이 문제를 해결하기 위한 절차다.
- 작성자 정보가 없는 기존 `articles.json`은 변경된 구조에 그대로 로드할 수 없다.
- `get_list_or_404(Article)`을 사용하는 목록 view는 게시글이 0건이면 404를 반환한다. 인증 성공을 확인할 때는 게시글이 존재하는지도 구분해서 확인한다.
- Vue가 토큰 없이 요청하면 IsAuthenticated 적용 뒤 목록 조회가 401이 된다. 로그인으로 받은 토큰을 요청에 넣어 해결한다.

## 시험 대비 핵심

- **인증 → 권한 → view** 순서다. 인증은 사용자 식별, 권한은 요청 허용 여부 판단이다.
- **TokenAuthentication**은 `Authorization: Token <값>`을 읽는다. 접두어 뒤 공백과 서버의 토큰 유효성을 확인한다.
- 토큰 인증에서 **미인증·잘못된 토큰은 401**, 인증된 일반 사용자의 관리자 권한 부족은 **403**이다.
- **전역 설정은 기본 정책**, view별 데코레이터는 해당 view의 정책을 재정의한다.
- **IsAuthenticatedOrReadOnly**는 GET·HEAD·OPTIONS를 허용하고 쓰기 요청은 인증을 요구한다.
- **작성자는 `serializer.save(user=request.user)`로 지정**하고 Serializer의 user는 읽기 전용으로 둔다.
- DRF 기본 토큰은 자동 만료되지 않으며 서버에서 삭제되면 무효가 된다. 인증이 필요한 요청마다 토큰을 전달한다.

====

# 12.09 Vue with DRF 03 — Auth with Vue & Custom User

## 1. Vue 인증의 전체 흐름

**폼 입력 → account store의 action → DRF 인증 API → 응답 key 저장 → Authorization 헤더 전송 → 서버 인증·권한 검사**

| 구분 | 관리할 내용 |
| --- | --- |
| 폼 컴포넌트 | 입력 중인 username·password·age와 제출 이벤트 |
| account store | token, 로그인 여부 getter, 회원가입·로그인·로그아웃 action |
| article store·작성 화면 | 보호 API 호출 시 account store의 토큰 참조 |
| Router | 로그인 상태에 따른 이동 제한 |

`/signup`은 SignUpView, `/login`은 LogInView로 연결한다. App의 RouterLink로 화면을 이동한다.

## 2. 회원가입과 로그인

### 폼과 payload

**payload**는 요청에서 전달하려는 실제 데이터다. 폼에서 ref의 값을 꺼내 객체로 만든 뒤 action에 전달한다.

```js
// SignUpView.vue 제출 함수
const signUp = function () {
  accountStore.signUp({
    username: username.value,
    password1: password1.value,
    password2: password2.value,
  })
}
```

폼의 `@submit.prevent="signUp"`은 기본 제출 동작을 막고 함수를 호출한다. `v-model.trim`은 입력을 반응형 변수와 연결하며 양 끝 공백을 제거한다. 비밀번호 입력은 `type="password"`로 표시한다.

회원가입과 로그인에서 요구하는 비밀번호 필드명이 다르다.

| 요청 | 전송 데이터 |
| --- | --- |
| 회원가입 | `{ username, password1, password2 }` |
| 로그인 | `{ username, password }` |
| 나이 필드 확장 후 회원가입 | `{ username, password1, password2, age }` |

### account store의 핵심 구조

```js
// src/stores/accounts.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'
import { useRouter } from 'vue-router'
import axios from 'axios'

export const useAccountStore = defineStore('account', () => {
  const API_URL = 'http://127.0.0.1:8000'
  const router = useRouter()
  const token = ref(null)
  const isLogin = computed(() => token.value ? true : false)

  const logIn = function ({ username, password }) {
    axios({
      method: 'post',
      url: `${API_URL}/accounts/login/`,
      data: { username, password },
    })
      .then(res => {
        token.value = res.data.key
        router.push({ name: 'ArticleView' })
      })
      .catch(err => console.log(err))
  }

  const signUp = function ({ username, password1, password2 }) {
    axios({
      method: 'post',
      url: `${API_URL}/accounts/signup/`,
      data: { username, password1, password2 },
    })
      .then(() => {
        logIn({ username, password: password1 })
      })
      .catch(err => console.log(err))
  }

  return { token, isLogin, logIn, signUp }
}, { persist: true })
```

- **응답 key를 token에 저장한 다음 이동**한다. 새 화면에서 보내는 요청이 저장된 토큰을 사용할 수 있다.
- 회원가입 성공 후 `password1`을 로그인용 `password`로 전달하면 자동 로그인까지 연결된다.
- persist 플러그인은 반환한 state를 저장·복원한다. username과 password를 영구 state로 두지 않고 action 인자로 사용한다.
- 스토어 내부 ref는 `token.value`, 컴포넌트 등에서 스토어로 접근할 때는 `accountStore.token`이다.

## 3. 보호된 요청에 토큰 보내기

```js
// article store 내부의 목록 조회
const accountStore = useAccountStore()

axios({
  method: 'get',
  url: `${API_URL}/api/v1/articles/`,
  headers: {
    Authorization: `Token ${accountStore.token}`,
  },
})
  .then(res => {
    articles.value = res.data
  })
  .catch(err => console.log(err))
```

게시글 생성 POST에도 같은 `headers`를 추가한다. 제목·내용은 `data`, 인증 토큰은 **headers.Authorization**에 넣는다. 서버의 IsAuthenticated를 통과하면 `request.user`가 작성자로 저장된다.

**토큰을 저장하는 일과 요청에 첨부하는 일은 별도다.** Pinia에 토큰이 있어도 요청 헤더에 넣지 않으면 해당 요청은 인증되지 않는다.

## 4. 로그인 상태와 네비게이션 가드

`isLogin`은 token의 유무에서 계산한 값이다. token이 바뀌면 computed가 다시 계산한다. **클라이언트의 토큰 보유 여부만 확인**하므로 서버가 토큰을 삭제했어도 true일 수 있다. 실제 유효성은 API 요청 시 서버가 검사한다.

```js
// router/index.js — router 생성 이후
router.beforeEach(to => {
  const accountStore = useAccountStore()

  if (to.name === 'ArticleView' && !accountStore.isLogin) {
    return { name: 'LogInView' }
  }

  if (
    (to.name === 'SignUpView' || to.name === 'LogInView') &&
    accountStore.isLogin
  ) {
    return { name: 'ArticleView' }
  }
})
```

- 비로그인 사용자가 목록으로 이동하면 로그인 화면으로 보낸다.
- 로그인 사용자가 가입·로그인 화면으로 이동하면 목록으로 보낸다.
- 조건에 맞지 않으면 이동을 계속한다.
- 위 조건은 ArticleView만 보호한다. CreateView 등 보호할 화면이 늘어나면 조건도 확장해야 한다.
- 프런트엔드 가드는 화면 이동을 제어한다. 서버의 권한 검사도 함께 유지해야 API 접근이 제한된다.

Local Storage의 토큰은 같은 사이트의 JavaScript가 읽을 수 있다. 다른 사람의 PC에서 사용한 뒤에는 로그아웃한다. 실제 서비스에서는 HttpOnly 쿠키 등 저장 방식을 검토할 수 있다.

## 5. 사용자 모델과 회원가입 Serializer 확장

### 모델에 age 추가

```python
# accounts/models.py
from django.db import models
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    age = models.PositiveIntegerField(null=True, blank=True)
```

**PositiveIntegerField**는 음수가 아닌 정수를 저장한다. `null=True`는 DB의 빈 값 허용, `blank=True`는 검증에서 빈 값 허용을 뜻한다.

`python manage.py makemigrations`와 `python manage.py migrate`로 필드를 DB에 반영한다. 빈 값을 허용하므로 기존 사용자 행을 유지하면서 추가할 수 있다.

### Vue 입력부터 요청까지 연결

```html
<input type="number" id="age" v-model.number="age">
```

`const age = ref(0)`를 만들고 payload에 `age: age.value`를 추가한다. account store의 signUp도 age를 받아 POST의 data에 포함해야 한다. `.number`는 입력을 숫자로 변환하는 데 사용한다.

**입력란 → payload → action → POST data → Serializer → User 모델**의 모든 단계가 연결되어야 저장된다.

### 회원가입은 성공했는데 age가 비어 있는 이유

기본 `RegisterSerializer`는 username·email·password1·password2를 처리한다. 모르는 추가 필드 age는 저장 과정에 자동으로 포함되지 않는다. **모델 필드 추가와 API의 입력·저장 처리 확장**이 모두 필요하다.

```python
# accounts/serializers.py
from dj_rest_auth.registration.serializers import RegisterSerializer
from rest_framework import serializers

class CustomRegisterSerializer(RegisterSerializer):
    age = serializers.IntegerField(min_value=0)

    def save(self, request):
        user = super().save(request)
        user.age = self.validated_data.get('age')
        user.save()
        return user
```

1. `IntegerField(min_value=0)`가 정수·최솟값을 검증한다. 음수 입력은 DB 저장 전에 400으로 거절한다.
2. `super().save(request)`가 기본 회원 정보와 비밀번호를 처리해 User를 생성한다.
3. 검증된 입력 `validated_data`에서 age를 읽어 사용자에 지정한다.
4. `user.save()`로 추가 필드를 반영하고 사용자를 반환한다.

이 선언의 Serializer에서는 age를 필수로 받는다. 모델에서 빈 값을 허용하는 설정과 API 입력의 필수 여부는 별개다.

```python
# settings.py
REST_AUTH = {
    'REGISTER_SERIALIZER': 'accounts.serializers.CustomRegisterSerializer',
}
```

**REST_AUTH**는 dj-rest-auth 설정이고, **REST_FRAMEWORK**는 DRF 인증·권한 등의 설정이다. 클래스를 작성한 뒤 REGISTER_SERIALIZER 경로를 등록해야 실제 회원가입 요청에 적용된다.

## 6. 참고 — 로그아웃

로그아웃은 **서버 토큰 무효화 → 클라이언트 토큰 제거 → 로그인 화면 이동** 순서로 처리한다.

```js
// account store 내부에 추가하고 return 객체에 logOut 포함
const logOut = function () {
  axios({
    method: 'post',
    url: `${API_URL}/accounts/logout/`,
    headers: {
      Authorization: `Token ${token.value}`,
    },
  })
    .then(() => {
      token.value = null
      router.push({ name: 'LogInView' })
    })
    .catch(err => {
      console.log(err)
      token.value = null
      router.push({ name: 'LogInView' })
    })
}
```

App의 `@submit.prevent="logOut"`에서 `accountStore.logOut()`을 호출한다.

- 로그아웃 요청에도 토큰이 필요하다. 헤더 없이 성공 응답이 오더라도 서버 DB에 해당 토큰이 남을 수 있다.
- 이미 무효화된 토큰으로 401이 반환돼도 클라이언트의 오래된 토큰을 지우면 다시 로그인할 수 있다.
- 예시의 catch는 오류 종류와 관계없이 로컬 상태를 비운다. 네트워크 실패라면 서버 토큰 삭제까지 성공한 것으로 간주할 수는 없다.
- DB 초기화 등으로 토큰이 무효가 되면 브라우저의 isLogin만 true인 상태가 생길 수 있다. 로컬 토큰을 제거하고 재로그인해 상태를 맞춘다.

## 7. 참고 — 환경 변수와 라이브러리

### Vite 환경 변수

**환경 변수**는 개발·테스트·운영 환경마다 달라지는 설정을 코드 밖에서 관리하는 값이다. Vite에서는 `.env.local`에 선언하고 `import.meta.env`로 읽는다.

```dotenv
VITE_API_URL=http://127.0.0.1:8000
```

```js
const API_URL = import.meta.env.VITE_API_URL
```

- 클라이언트에서 사용할 변수명에는 **VITE_** 접두어를 붙인다.
- 이름과 값은 `=`로 연결한다.
- VITE_ 변수는 빌드 결과에 포함되어 브라우저에서 확인할 수 있다. API 서버 주소 등 공개해도 되는 설정에 사용한다.
- Django SECRET_KEY 등 **비밀 키는 서버 환경 변수로 관리**한다. `.env.local`에 적었다는 사실만으로 클라이언트 값이 비밀이 되지는 않는다.

### 주요 도구의 역할

| 도구 | 역할 |
| --- | --- |
| `pinia-plugin-persistedstate` | Pinia state를 브라우저 저장소에 보관·복원 |
| `axios` | HTTP 요청과 응답 처리 |
| `djangorestframework` | Django REST API 구현 |
| `django-cors-headers` | CORS 응답 헤더 처리 |
| `dj-rest-auth` | 인증 기능의 API 엔드포인트 제공 |
| `dj-rest-auth[with-social]` | 회원가입 구성에 필요한 django-allauth 등의 추가 의존성 설치 |
| Awesome Vue.js | Vue 관련 자료를 모은 목록 |
| Vuetify | Vue UI 라이브러리 |

## 시험 대비 핵심

- **로그인 응답의 `res.data.key`를 token에 저장**하고 보호된 요청마다 `Authorization: Token <값>`을 전송한다.
- **isLogin은 토큰 유무에서 계산한 getter**다. 서버의 토큰 유효성을 보장하지 않는다.
- **beforeEach**는 이동 전에 실행하며 조건에 따라 다른 route를 반환해 리다이렉트한다. 보호할 화면을 조건에 포함해야 한다.
- **모델에 필드를 추가한 뒤 migrate**를 수행하고 Vue 입력·payload·POST data·Serializer까지 연결해야 값이 저장된다.
- **CustomRegisterSerializer**는 age 선언과 검증, 기본 save 호출, age 저장, 반환을 처리한다. REST_AUTH의 REGISTER_SERIALIZER에 등록한다.
- **로그아웃**은 서버로 토큰을 보내 무효화하고 로컬 token도 지운다. 클라이언트 상태 제거와 서버 삭제 성공을 구분한다.
- **VITE_ 환경 변수는 클라이언트에 공개**된다. 비밀 값은 서버에서 관리한다.
