https://www.youtube.com/watch?v=JB_yU6Oe2eE&t=27s

### Promise 란
프로미스는 비동기 동작을 지원하는 javaScript object 클래스이다.

보통 네트워크 통신이나 파일 읽기 등의 시간이 걸리는 작업에 사용한다.

### 1. state
- `pending` -> `fufilled` or `rejected`

### 2. Producer(제공자), Cunsumer(사용자)
```js
//1. Producer
const promise = new Promise((resolve, reject) => {
  //doing some heavy work
  console.log('doing something...');
  setTimeout(()=> {
    resolve('ellie'); //작업이 완료되면 resolve 콜백함수를 호출
    //reject(new Error('no network')); //또는 reject 콜백함수를 호출
  }, 2000);
});
```
- 주의! 새로운 Promise가 만들어졌을 때는 executor 함수가 바로 실행된다.

```js
//2. Consumers: then, catch, finally
promise
  .then((value) => { 
    console.log(value); //resolve에서 전달받은 값
  })
  .catch(error => {
    console.log(error);
  });
```
- then은 똑같은 Promise를 리턴하기 때문에 catch를 다시 호출할 수 있다. 이것을 체이닝이라고 한다.
- then은 값을 바로 return해도 되고, Promise를 return 해도 된다.

## 프로미스 체이닝, 오류 처리
- then에서 return하는 파라미터가 같을경우 생략할 수 있다.
<img width="944" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/ffbae06b-e715-4282-bd8a-eac3df18eada">

## 콜백 지옥 예제를 프로미스를 사용해서 깔끔하게 바꿀수 있다
### 적용 전 코드

<img width="825" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/ad2f3f55-ceaf-414b-b97e-0e741d2a90a1">
<img width="886" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/b1ebd0cf-143d-407f-92aa-d18ddc91dab3">

### 프로미스 적용 후

<img width="911" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/66c83b06-4e2b-41bf-b10c-b3fe47e09681">
<img width="898" alt="image" src="https://github.com/ulzcq/js_study/assets/43891587/c2e69444-f42a-41e9-80ab-3884346c453e">


