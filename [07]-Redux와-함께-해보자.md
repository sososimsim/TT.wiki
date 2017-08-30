데이터 관리는 모두 redux로 옮겨본다. 

redux는 어플리케이션의 상태들을 관리하는 방안으로 제안된 Flux아키텍처를 실제로 구현한 구현체 중 가장 널리 쓰이고 있는 라이브러리입니다.     
즉, react에 한정되어서 사용하는 건 아니고 어디든 사용할 수 있습니다. 
하지만 주로 react와 세트처럼 묶여서 쓰이고 있기는 합니다. 
![flux의 데이터 흐름](https://dpo58vnxvi356.cloudfront.net/simsim0709-gmail-com/image/1d03eda3-9d78-41c9-b0e7-bea1a74fb64a.png)

![redux에서 쓰이는 용어들과 flux아키텍처의 관계](https://dpo58vnxvi356.cloudfront.net/simsim0709-gmail-com/image/1529a52b-564a-4bf7-ef80-f03ff9311151.png)

react에서 사용하기 위해서는 두 가지를 설치해야 합니다. 
- 일단 [redux](https://www.npmjs.com/package/redux)
- 그리고 react와 redux를 이어주는 [react-redux](https://www.npmjs.com/package/react-redux)     

둘 다 npm으로 설치해봅니다. 
```bash
> npm install --save redux react-redux
```

그리고 
- Action : 어플리케이션에서 하는 작업에 대한 정보를 담은 객체
- Reducer : 액션에 따라 적절한 상태를 되돌려주는 함수
- Store : 어플리케이션의 전체 상태 데이터를 들고있는 친구         

를 순서대로 만듭니다. 
다 한꺼번에 하면 복잡시러우니까, '새로운 오늘의 할 일(Today's Todo)를 추가한다'를 기준으로 먼저 해봅니다. 

#### Action 
액션은 어떤 작업을 할 지에 대한 정보를 지니고 있는 객체입니다. 
액션은 대문자와 _ 를 사용하여 이름을 짓습니다. 
TT앱에서 필요한 액션들은...
```
- 오늘의 할 일을 추가한다.
- 오늘의 할 일을 완료한다.
- 오늘의 할 일을 완료 처리했던 걸 취소한다. (...이렇게밖에 말 못하나....?;;;)
- 오늘의 할 일을 삭제한다.

- 하려고 했던 일을 완료한다.
- 하려고 했던 일을 완료 처리했던 걸 취소한다. 
```
일단 이정도가 있을 거 같아요. 이걸 그대로 영어로 옮깁니다. 
```
- ADD_TODAYS_TODO
- COMPLETE_TODAYS_TODO
- RESET_TO_NOT_COMPLETED_TODAYS_TODO
- DELETE_TODAYS_TODO

- COMPLETE_TRIED_TODO
- RESET_TO_NOT_COMPLETED_TRIED_TODO
```

그리고 이 액션들을 코드로 옮깁니다. 
```javascript
//src/actions/actionTypes.js
export const ADD_TODAYS_TODO = "ADD_TODAYS_TODO";
export const COMPLETE_TODAYS_TODO = "COMPLETE_TODAYS_TODO";
export const RESET_TO_NOT_COMPLETED_TODAYS_TODO = "RESET_TO_NOT_COMPLETED_TODAYS_TODO";
export const DELETE_TODAYS_TODO = "DELETE_TODAYS_TODO";

export const COMPLETE_TRIED_TODO = "COMPLETE_TRIED_TODO";
export const RESET_TO_NOT_COMPLETED_TRIED_TODO = "RESET_TO_NOT_COMPLETED_TRIED_TODO";
```
#### Action은 객체입니다. 
그 객체에는 `type`과 `payload`가 있습니다. 
`type`은 필수로 있어야 하고, `payload`는 액션의 종류에 따라 있을 수도, 없을 수도 있습니다. 
```javascript 
//Action은 이렇게 생긴 객체입니다.
{
    type: "ADD_TODAYS_TODO", 
    payload: {추가할 오늘의 할 일 정보}
}

//만약 할일 전체를 완료 상태로 체크한다는 액션이 있다면, 추가적인 정보가 필요 없이 그냥 있는 할일들을 몽땅 완료처리하면 될테니 payload가 없을 수도 있습니다. 
{
    type: "COMPLETE_ALL_TODO"
}
```

이런 모양의 객체를 매번 생성하기에는 번거롭고, 읽기에도 좋지 않기 때문에 `ActionCreator`라는 친구를 추가로 만들어줍니다. 
```javascript
//src/actions/index.js
//actions 디렉토리만 불러왔을 때에 바로 이 ActionCreator가 로드되도록 하기 위해 파일 이름을 index.js로 짓습니다.
//만약 하나에 다 담기에는 많다면 actions의 종류에 따라 적절히 파일을 나눠줍니다. 

//미리 정의해두었던 action들을 불러옵니다.
import * as actions from './ActionTypes';

//적절한 액션을 돌려주는 액션생성자ActionCreator들을 정의하고, export합니다. 
export function addTodaysTodo(todo){
  return {
    type: actions.ADD_TODAYS_TODO,
    todo: todo
  }
}

export function toggleTodaysTodo(todo){
  if (todo.completed) {
    return {
      type: actions.RESET_TO_NOT_COMPLETED_TODAYS_TODO,
      todo: todo
    }
  } else {
      type: actions.COMPLETE_TODAYS_TODO,
      todo: todo
  }
}

export function deleteTodaysTodo(todo){
  return {
    type: actions.DELETE_TODAYS_TODO,
    todo: todo
  }
}

export function toggleTriedTodo(todo){
  if (todo.completed) {
    return {
      type: actions.COMPLETE_TRIED_TODO,
      todo: todo
    }
  } else {
      type: actions.RESET_TO_NOT_COMPLETED_TRIED_TODO,
      todo: todo
  }
}

```

#### Reducer 
이제 이 액션들을 가지고 실제로 변화를 만들어줄 reducer를 정의합니다.     
reducer는 
- 상태 변화를 만드는 함수입니다. 
- 이 함수는 순수해야 합니다(순수함수)
    ```
    순수하다는 것은 다음을 만족하는 것을 말합니다. 
    - 비동기 작업이 없어야 한다.
    - 전달받은 인수를 변경하는 작업은 없어야 한다. 
    - 같은 인수를 넣었다면 같은 결과가 나와야 한다. 
    ```

결과적으로 이러한 reducer가 하는 것은 **이전 상태**와 **액션**을 받아서, 그 액션에 따라 변경되는 **새로운 상태**를 반환해주는 것입니다. 
```
(previousState, action) => newState 
```
중요한 것은 이전의 상태를 변경하는 것이 아니라 **새로운 상태**를 반환한다는 부분입니다.    
즉 reducer안에서는 전달 받은 이전의 상태를 바꾸는 작업이 아니라, 이전의 상태를 복사해서, 그걸 가지고 만든 새로운 상태를 돌려주어야 합니다. 

reducer를 작성해봅시다.
> 각 reducer에 있는 기본값들은 따로따로 쓰고 combine할 때 합쳐지는건가??
> {todaysTodos: [/*...*/], triedTodos: [/*...*/]}가 기본값이 아니라, ㄹ
> todaysTodo reducer에서는 그냥 todaysTodos의 기본 데이터를 배열로 넣고, triedTodo reducer에서는 또 그냥 triedTodos 기본 배열을 넣고....? 

reducer가 2개 이상이라면, `combineReducers`를 사용해 하나로 합쳐주어야 합니다. 
```javascript
//src/reducers/index.js
import { combineReducers } from 'redux';

//합칠 reducer들을 불러옵니다.
import todaysTodo from './todaysTodo';
import triedTodo from './triedTodo';

const reducers = combineReducers({
  todaysTodo, triedTodo
});

export default reducers;
```

#### Store
redux를 사용하는 어플리케이션에서 store는 하나만 있어야 합니다. 
redux의 `createStore`를 사용하여 Store를 만들 수 있습니다. 
```
createStore(reducers) => store
```

어플리케이션의 index.js에서 스토어를 만들어봅니다. 
```javascript
//src/index.js
import { createStore } from 'redux';
import reducers from './reducers';

const store = createStore(reducers);
```
끝! 스토어를 만들었어요. 

#### 스토어와 함께 할 수 있는 일들 
#### dispatch(action) : action을 reducer로 보냅니다.     
dispatch가 실행되면 store는 현재 자신의 상태와, 전달받은 action을 reducer로 함께 전달합니다. 그러면 reducer는 action의 type에 따라 필요한 변화가 무엇인지 알아내어, 상태를 변경하고, 변경한 상태를 store로 되돌려줍니다. 
#### getState() : 현재 store의 상태를 반환합니다. 
#### subscribe(listener) : 상태가 바뀔 때마다 실행할 콜백함수(listener)를 등록합니다. 
구독을 취소하고 싶다면 subscribe()가 반환해주는 걸 다시 실행하면 됩니다. 
```javascript
const unsubscribe = subscribe(listener);
unsubscribe();
```

이렇게 해서 액션, 리듀서로 만든 스토어를 `<App/>`에 props로 넣어주고, 하위 컴포넌트들에서 사용할 수 있습니다.     
하지만 그러면 결국 또 자식으로, 그 자식의 자식으로 계속 store를 내려주어야 하는 상황이 생기게 되는데,    
이런 상황을 방지하고 react에서 redux를 좀 더 효율적으로 쓸 수 있도록 하기 위해 사용하는 것이 react-redux입니다. 

#### react-redux
react-redux에서 중요한 것이 2가지 있습니다. 
- Provider
- connect 

#### Provider 
Provider는 하나의 컴포넌트입니다. 
```javascript
<Provider store={store}>
    <App/>
</Provider>
```
요렇게 어플리케이션을 Provider로 감싸서 store를 넣어주면, Provider가 복잡한 일들을 알아서 해결해줍니다. 

#### connect 
Provider로 감싸주고, store를 내려주었어도 아직 컴포넌트에서 실제로 store를 사용할 수는 없습니다.     
실제로 내려주는 store를 사용하기 위한 것이 connect함수입니다.     
connect함수는 컴포넌트를 redux에 연결하는 또다른 함수를 반환해줍니다.     
```
connect([...options])
```
반환되는 함수에 컴포넌트를 넣어서 실행하면, redux에 연결된 **새로운** 컴포넌트가 반환됩니다. 
```javascript
connect()(Component)
```

#### connect의 옵션들
```javascript
connect()(Component)
```
이렇게 connect에 전달한 옵션이 별도로 없으면 this.props.store로 접근할 수 있습니다. 
즉, 컴포넌트 안에서 필요한 부분에서 
```javascript
todos = { this.props.store.getState() } 
```
와 같이 사용할 수 있는 것이죠.     

하지만 옵션을 적절히 주면 더 깔끔하게 사용할 수 있습니다.     
connect함수에 전달할 수 있는 옵션들은 이런 것들이 있습니다.     
````javascript
connect(
    [mapStateToProps], 
    [mapDispatchToProps], 
    [mergeProps], 
    [options]
);
````
이 중 `mapStateToProps`, `mapDispatchToProps`, `mergeProps`는 함수 형태의 파라미터입니다. 
- mapStateToProps : state를 파라미터로 받아서 state를 해당 컴포넌트의 props로 연결해줍니다. 
- mapDispatchToProps : 마찬가지로 dispatch를 받아서, props로 연결해줍니다. 

#### 참고 링크 
https://www.vobour.com/book/view/SiDR6QXtoCayx7afd