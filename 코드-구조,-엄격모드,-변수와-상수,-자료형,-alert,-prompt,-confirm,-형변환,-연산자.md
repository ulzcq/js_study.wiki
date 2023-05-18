**2.1 Hello, World!**

- 스크립트를 별도의 파일에 저장 → 브라우저가 스크립트를 다운 받아 캐시에 저장 후 가져와 사용하므로 성능 상 이점이 있음

**2.2 코드 구조**

- `<script>` 태그는 `src` 속성과 내부 코드를 동시에 가지지 못함
- 세미콜론은 생략할 수 있지만 세미콜론을 사용하는 것이 더 안전

**2.3 엄격 모드**⭐

- 호환성 이슈를 위해 엄격모드에서만 js 문법 변경사항이 활성화되도록 `‘use strict’`는 최상단에 위치시켜야 함(함수 본문 맨 앞에 위치시켜 해당 함수만 엄격모드로 실행하는 것도 가능)
- 코드를 클래스와 모듈을 사용해 구성한다면 `"use strict"` 생략가능

**2.4 변수와 상수 (let, const)**

- 변수 명명 규칙:
    1. 변수명에는 오직 문자와 숫자, 그리고 기호 `$`와 `_`만 들어갈 수 있다.
    2. 첫 글자는 숫자가 될 수 없다.
- 상수에는 const 사용, 변경 불가능. ‘하드 코딩한’ 값의 별칭을 만들 때 대문자로 명명

**2.5 자료형**⭐

- 8가지 기본 자료형
- 자료의 타입은 있지만 저장되는 값의 타입은 언제든지 바꿀 수 있는 ‘동적타입 언어임
    
    1) **숫자형** : `Infinity`(무한대), `-Infinity`, `NaN`(계산 중에 에러가 발생했다는 것을 나타내주는 값. 부정확하거나 정의되지 않은 수학 연산을 사용하면 계산 중에 에러가 발생하는데, 이때 `NaN`이 반환됨)
    
    2) **BigInt** :  `(253-1)`(`9007199254740991`) 보다 큰 값 혹은 `-(253-1)` 보다 작은 정수 표현 시 사용
    
    ```jsx
    // 끝에 'n'이 붙으면 BigInt. 길이에 상관없이 정수를 나타낼 수 있음
    const bigInt = 1234567890123456789012345678901234567890n;
    ```
    
    3) **문자열** : “와 ‘의 구분 없음. 백틱```으로 변수나 표현식을 감싼 후 `${…}`안에 넣어주면 원하는 변수나 표현식을 문자열 중간에 넣을 수 있음
    
    - char 같은 글자형은 지원하지 않음
    
    ```jsx
    let name = "John";
    
    // 변수를 문자열 중간에 삽입
    alert( `Hello, ${name}!` ); // Hello, John!
    
    // 표현식을 문자열 중간에 삽입
    alert( `the result is ${1 + 2}` ); // the result is 3
    ```
    
    4) **boolean형** : true, false
    
    5) **null 값** : 다른 언어의 Null과 성격이 다름. ’존재하지 않는(nothing)’ 값, ‘비어 있는(empty)’ 값, ‘알 수 없는(unknown)’ 값
    
    5) **undefined 값** : 값이 할당되지 않은 상태일 때 자동으로 할당됨. 명시적 할당 가능하지만 권장X null 쓰기
    
    6) **객체형** : 데이터 컬렉션이나 복잡한 개체(entity)를 표현. 객체형을 제외한 다른 자료형은 primitive 자료형임
    
    7) **심볼형** : 객체의 고유한 식별자를 만들 때 사용됨
    
    7) **typeof 연산자** : 인수의 자료형을 반환. `typeof x` 또는 `typeof(x)` 로 사용
    
    ```jsx
    typeof undefined // "undefined"
    typeof 0 // "number"
    typeof 10n // "bigint"
    typeof true // "boolean"
    typeof "foo" // "string"
    typeof Symbol("id") // "symbol"
    typeof Math // "object"  (1) 내장 객체는 객체형
    typeof null // "object"  (2) null은 객체가 아니지만 하위 호환성 유지를 위한 오류로 이런 것
    typeof alert // "function"  (3) 함수는 객체형이지만 하위 호환성 유지를 위해 남은 특징
    ```
    

**2.6 alert, prompt, confirm을 이용한 상호작용**

브라우저는 사용자와 상호작용할 수 있는 세 가지 함수를 제공

- alert : 모달 창 → 확인 버튼 누르기 전까지 페이지의 나머지 부분과 상호작용이 불가능
- prompt : `result = prompt(title, [default]);`  실행 시 다음 같은 모달 창 띄어줌
    - 사용자가 입력 필드에 기재한 문자열을 반환. 사용자가 입력을 취소한 경우는 `null` 반환
    
> **인수를 감싸는 대괄호 `[...]`의 의미**
> `default`를 감싸는 대괄호는 이 매개변수가 필수가 아닌 선택값이라는 것을 의미

<img src="https://github.com/ulzcq/js_study/assets/43891587/4c455d29-3091-495a-a648-0e113fee3783.png" width="50%" height="50%"/>

- confirm : question(질문)을 받아 띄우고 확인버튼을 누르면 true, 그외는 false

<img src="https://github.com/ulzcq/js_study/assets/43891587/fcdcd8bc-f1be-4346-b90e-2b6d2cd321cb.png" width="50%" height="50%"/>


**2.7 형 변환**

- 문자형으로 변환   `alert(변수);`  `String(변수);`
- 숫자형으로 변환  : 숫자형 값을 문자 기반 폼(form)을 통해 입력받는 경우엔 명시적 형 변환이 필수
    
    ```jsx
    alert( "6" / "2" ); // 3, 문자열이 숫자형으로 자동변환된 후 연산이 수행됩니다.
    
    Number(”123”); // 문자열 "123"이 숫자 123으로 변환됩니다.
    Number("   123   "); // 123
    Number("123z");      // NaN ("z"를 숫자로 변환하는 데 실패함)
    
    Number(true);        // 1
    Number(false);       // 0
    Number(null);        // 0
    Number(undefined);   // NaN  *주의
    ```
    
- 불린형으로 변환
    
    ```jsx
    Boolean(1);        // true
    Boolean(0);        // false
    Boolean("hello");  // true
    Boolean("0");      // true  *주의
    Boolean(" ");      // true  *주의
    Boolean("");       // false (빈 문자열)
    ```
    

**2.8 기본 연산자와 수학**

- 거듭제곱 연산자 `**`  정수가 아닌 숫자에 대해서도 동작

```jsx
alert( 2 ** 4 ); // 16 (2 * 2 * 2 * 2)
alert( 4 ** (1/2) ); // 2 (1/2 거듭제곱은 제곱근)
```

- `+`로 문자열 병합(연결) 시 문자열이 아닌 자료형도 문자열로 변환됨
- `-` 나 `/` 로 연산 시 숫자형으로 바뀐 후 연산 진행됨
- `+문자열` → 숫자형으로 변환됨, `Number(..)`와 동일한 역할

```jsx
let apples = "2";
let oranges = "3";

// 이항 덧셈 연산자가 적용되기 전에, 두 피연산자는 숫자형으로 변화합니다.
alert( +apples + +oranges ); // 5 -> 단한 연산자가 먼저 실행됨
```

- 연산자 우선순위 →  [**[우선순위 테이블(precedence table)](https://developer.mozilla.org/en/JavaScript/Reference/operators/operator_precedence)**](https://developer.mozilla.org/en/JavaScript/Reference/operators/operator_precedence)
    - 동일한 기호의 단항 연산자는 이항 연산자보다 우선순위가 더 높다
- 할당 연산자

```jsx
let a = 1;
let b = 2;

let c = 3 - (a = b + 1); // 이렇게 짜면 안됨. 그냥 라이브러리 동작원리를 이해하기 위함

alert( a ); // 3
alert( c ); // 0

let a, b, c;
a = b = c = 2 + 2; //전부 4가 할당됨. 되도록 이렇게 짜지 말고 줄을 나눠 작성하기(가독성)
```

- 증/감 연산자 : 변수에만 사용가능
    - '코드 한 줄엔, 특정 동작 하나’에 관련된 내용만 작성하는 게 좋음
    - 안 좋은 예시:  `alert( 2 * counter++ );`
- 쉼표 연산자 :  한 줄에서 여러 동작을 처리하려는 복잡한 구조에서 사용
    - 프레임워크 이해용, 가독성 안좋으니 진짜 필요한 경우에만 사용할 것

```jsx
let a = (1 + 2, 3 + 4); // a = 1 + 2는 평가가 되지만 결과가 버려짐 
alert( a ); // 7 (3 + 4의 결과)

let a = 1 + 2, 3 + 4; //  a = 3, 7 에서 a = 3 이 실행되고 7은 무시됨
alert( a ); //3
```

**2.9 비교 연산자**

- 자바스크립트는 ‘사전’ 순으로 문자열을 비교 ← ‘사전편집(lexicographical)'순 = 유니코드 순
- 비교하려는 값의 자료형이 다른 경우
    - 문자, 숫자 비교 → 이 값들이 숫자형으로 바뀐 후 비교
    - boolean, 숫자 비교 → true=1, false=0으로 바뀐 후 비교
- **동등 연산자** `==`
    - `==`는 0과 false를 구분하지 못함 → 일치 연산자 `===`로 해결
    - null과 undefined를 구분하지 못함 →  **산술 연산자나 기타 비교 연산자 `<`, `>`, `<=`, `>=`를 사용하여 비교 (undefined는 다른 값과 비교 불가능함)**
        
        ```jsx
        alert( null > 0 );  // (1) false
        alert( null == 0 ); // (2) false, ==는 null 형변환 하지 않음
        alert( null >= 0 ); // (3) true
        ```
        
- **일치 연산자(strict equality operator):**  **형 변환 없이 값을 비교할 수 있음**
    - 불일치 연산자 `!==` 도 있음
    
    ```jsx
    alert( 0 === false ); // false, 피연산자의 형이 다르기 때문
    ```