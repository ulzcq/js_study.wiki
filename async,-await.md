### async를 써보자
<img width="973" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/d8a5ba38-0947-45a5-a6c8-cecc83080596">

- async를 함수앞에 붙이면 return할 때 프로미스로 감싸지 않아도 프로미스로 결과값이 나온다
- Promise도 너무 중첩되면 콜백지옥처럼 된다

<img width="982" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/5021f501-7f0d-4faf-a437-c4bd8e70af2f">

- await을 안붙이면 바깥에서 함수를 호출할 때 함수의 결과를 .then으로 사용해야한다
- await은 async가 붙은 함수안에서만 쓸 수 있으며, 끝날때까지 기다려주는 역할을 한다.
- async, await을 쓰면 try catch문으로 에러처리를 할 수 있다. pickFruits안에서 적용할 수있당.

### 병렬적으로 수행해서 받아올때 동기화 시키기
순차적으로 진행했을 때 비효율적일 경우 다음과 같이 개선할 수 있다. 

프로미스를 생성해(만들자 마자 바로 실행된다) 병렬적으로 기능을 수행한 후, 받아올때만 동기화를 시켜주는 것이다.

<img width="969" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/b7cd4cea-5380-4f1d-8338-0b7ea863d7cf">

이렇게 쓰지말고 Promise가 제공하는 API를 사용하자.

### 유용한 API 사용하기
- 모든 프로미스들이 병렬적으로 받아와질때까지 모아주는 `Promise.all`
- 먼저 수행되는 프로미스 하나만 받아오는 `Promise.race`
<img width="971" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/870b5caf-1570-45a1-9b27-c3387e3f2847">
