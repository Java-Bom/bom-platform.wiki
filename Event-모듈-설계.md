# Event 모듈 설계

**Event 모듈 Class Diagram**

![image](https://user-images.githubusercontent.com/34976178/103864345-c2cf8b80-5105-11eb-9579-91eaeea51d2d.png)


**Event 모듈 클래스**

| Class                   | 설명                                                         |
| ----------------------- | ------------------------------------------------------------ |
| Event                   | 쓰레드가 처리할 Event 인터페이스                             |
| EventService            | Event가 어떤 작업을 처리할지 정의할 수 있는 EventService 인터페이스 |
| EventBroker             | BlockingQueue 기반의 Event Container                         |
| EventBrokerGroup        | Event타입에 맞는 EventBroker에 Event를 push하거나 poll하는 클래스 |
| EventConsumer           | Event를 처리하도록 알맞은EventThreadPoolExecutor에 Event를 뿌려주는 클래스 |
| EventThreadPoolExecutor | ThreadPoolTaskExecutor에 Event를 뿌려 지정한 작업을 수행하도록 하는 클래스 |



**Event 처리 흐름**

![image](https://user-images.githubusercontent.com/34976178/103864355-c6fba900-5105-11eb-8718-6ed7bb71df6f.png)
