## 고민 포인트 정리

- 🤔 고민: **ES 모듈의 export/import 방식이 헷갈린다. 예전에 한 번 공부한 적은 있었는데, 이번에 다시 한 번 정리를 하고 가야겠다.**
- ✅ 해결: 

JavaScript와 TypeScript에서는 주로 다음 두 가지 방법으로 모듈을 내보내고 가져옵니다.

#### 1. Named Export (이름을 명시하는 방식)

- 모듈에서 여러 개의 값을 내보낼 때 주로 사용합니다.
- 내보낼 때 이름을 정확히 지정해야 합니다.

<br/>

📌 예시: 모듈 내보내기 (export)

```ts
// MyComponent.tsx
export const MyComponent = () => {
  return <div>Hello!</div>;
};
```

여러 개를 export하는 것도 가능합니다.

```ts
// utils.ts
export const sum = (a, b) => a + b;
export const multiply = (a, b) => a * b;
```

📌 예시: 모듈 가져오기 (import)

```ts
// 사용할 때는 중괄호 {}를 써서 가져옵니다.
import { MyComponent } from './MyComponent';
```

여러 개를 동시에 가져오는 것도 가능합니다.

```ts
import { sum, multiply } from './utils';
```

가져올 때 이름은 정확히 일치해야 합니다.

<br/>

#### 2. Default Export (기본 방식)

- 모듈에서 하나의 주요 값만 내보낼 때 주로 사용합니다.
- 하나의 모듈에서 오직 하나만 사용 가능합니다.

📌 예시: 모듈 내보내기 (export default)

```ts
// MyComponent.tsx
const MyComponent = () => {
  return <div>Hello!</div>;
};

export default MyComponent;
```

📌 예시: 모듈 가져오기 (import)

```ts
// 중괄호 없이 자유로운 이름으로 가져올 수 있습니다.
import MyComponent from './MyComponent';
```

이름을 다르게 쓰는 것도 가능합니다.

```ts
import WhateverNameYouWant from './MyComponent';
```

그렇지만, 가독성을 위해 원본 이름과 동일한 이름을 사용하는 것을 권장한다고 합니다.


<br/><br/>

<!--
- 🤔 고민: ** **
- ✅ 해결:

<br/><br/>
-->
