# Async

Async block device를 만들기 위해서, 먼저 async에 대해 알아보는 것이 과제에 도움이 될 것 같아서 한 페이지 작성해 봅니다. 

rust에서 "async" 기능을 사용하기 위해서 일반적으로 async keyword를 아래처럼 붙여줍니다. 

~~~~
async fn func_name() -> u32 {
    // do something 
}
~~~~

그리고 실제 사용 시 func_name().await()을 사용하면 asynchronous 하게 동작합니다. 

아주 간단해 보이는 이 개념들 내부에 어떤 것들이 있는지 살펴 보겠습니다. 

먼저, 위에서 정의한 함수 func_name()은 아래와 같습니다. 

~~~~
fn func_name() -> impl Future<Output = i32> {
    // do something
}
~~~~

우리가 asynchronous 한 동작을 위해 사용하는 async 는 실제로는 "Future" 라는 tait을 implementation 하고 있는 것입니다. 

아마도 이름에서 짐작할 수 있듯이 Future trait은 c++의 future와 비슷한 동작을 할거라고 예상됩니다. 

이 부분에 대해서 먼저 살펴보고, 이러한 동작과 밀접한 관련이 있는 Executor에 대해서 살펴 보겠습니다. 


# Future trait

trait이란
Future 내부 설명

# Executor

Executor란, 내부 설명

