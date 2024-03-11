# 📚 학습 내용
<br>

# ✏️ 웹 서버 1단계 - index.html 응답

## 1. Thread 클래스와 Runnable 인터페이스는 정확히 무엇이 다른 것일까?
클래스와 인터페이스 이름만 봐도 다른거아냐?라고 할 수 있지만, 조금 헷갈리는 부분이 있어 정리하게 되었다. <br><br>
Oracle의 [Thread 공식문서](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html)에서 보면 아래와 같이 Runnable 인터페이스를 구현하고 있다. 

<img width="210" alt="스레드implement" src="https://github.com/zzawang/be-was-neon/assets/103445254/adb5aa90-f556-493f-81b5-b04ba6215f98">

<br><br>

그런데, 생성자에 들어갈 수 있는 인자를 보면 Runnable이 들어가 있다.

<img width="617" alt="스레드constructor" src="https://github.com/zzawang/be-was-neon/assets/103445254/6f515f0b-e071-4b4d-b172-7a480642d318">


Runnable 인터페이스를 구현하고 있는데 생성자에 Runnable를 주입한다..? 🤔 <br><br><br><br>


이에 대해 설명하려면 우선 스레드를 생성하는 방법부터 알아야한다. 스레드를 생성하는 방법은 2가지가 있다.<br><br>
**1. Thread 클래스를 사용하여 쓰레드를 생성하는 것** <br>
Thread 클래스를 상속하고 run() 메서드를 오버라이드하여 원하는 작업을 수행한 후 start()메소드를 통해 스레드를 시작한다.
```java
public class MyThread extends Thread {
    public void run() {
        // 스레드가 수행할 작업들 ...
    }

    public static void main(String[] args) {
        MyThread thread = new MyThread();
        thread.start();
    }
}
```

<br><br>

**2. Runnable 인터페이스를 구현하여 스레드를 생성하는 것** <br>
Runnable 인터페이스를 구현한 후, 이를 Thread 클래스의 생성자에 전달하여 스레드를 생성한다. <br>
```java
public class MyRunnable implements Runnable {
    public void run() {
        // 스레드가 수행할 작업들 ...
    }

    public static void main(String[] args) {
        MyRunnable myRunnable = new MyRunnable();
        Thread thread = new Thread(myRunnable);
        thread.start();
    }
}
```

여기서 Thread의 생성자에 들어가는 Runnable은 당연하겠지만 **Runnable 인터페이스의 구현체이다.** 여기서 나의 궁금점은 
> Runnable를 구현하고 있는 Thread의 인자에 왜 Runnable를 넣는 것인가?
<br>

Runnable을 구현한 클래스는 인스턴스화한 Thread 인스턴스에 자신을 대상으로 전달하여 Thread를 subclassing하지 않고도 실행할 수 있다. Runnable 인터페이스에는 `run()` 메서드가 정의되어 있는데, 이 메서드에 원하는 작업을 작성하면 스레드가 해당 작업을 실행할 수 있다. 즉, Runnable 인터페이스 구현체를 인자로 받으면 `thread.start()`를 했을 때 Runnable 인터페이스 구현체 내부의 `run()`메소드를 실행하는 것이다. <br> 
 
🤓 내 식대로 비유를 하자면, 스레드의 `start()`메소드가 턴테이블이라면, 스레드 또는 Runnable 인터페이스 구현체의 `run()`메소드는 LP판인 것이다.

<br>

Runnable 인터페이스를 구현하여 스레드를 생성하는 방법을 사용하면 여러 장점이 있다. Thread 클래스를 상속받으면 다른 클래스를 상속받을 수 없지만, Runnable 인터페이스를 구현하는 방법을 사용하면 **다중 상속의 제약이 없어지므로 유연성이 향상된다.** 또한, Runnable은 익명 객체 및 람다로 사용할 수 있지만 Thread는 별도의 클래스를 만들어야 하고 더 많은 자원이 필요하다. 그렇다고 Runnable를 사용하는 것이 무조건 좋냐?는 아니다. 상황에 따라 Thread 클래스를 직접 상속받아야 할 때도 있다.

<br>

하지만, 위와 같이 Thread와 Runnable을 직접 사용하는 방식들은 한계점이 존재한다. 이 방식들은 초기 자바에서 사용했던 방식으로 저수준이며 값의 반환이 불가능하다. 또한, 매번 스레드를 생성하고 종료하면서 오버헤드가 발생하고 관리가 어렵다. 이와 같은 문제점들을 개선시키기 위해 자바5부터 **Executor**, **ExecutorService**, **ScheduledExecutionService**와 **Callable**, **Future**가 등장하였고 자바8부터는 **CompletableFuture**가, 자바 19(정식으로는 21)부터는 **Project Loom**이라는 가상 스레드를 사용하는 방식이 도입되었다고 한다.

<br><br><br>

## 2. Client와 연결될 때의 Port번호는 무엇일까?
HTTP Request Header에서 위의 한 줄만 읽어 logger.debug()를 통해 출력하였더니 아래와 같은 결과가 나왔다. <br>

<img width="1442" alt="port" src="https://github.com/zzawang/be-was-neon/assets/103445254/4ceb9a06-7905-4e70-bab7-107a43997013">

8080 Port로 소켓 서버를 생성하고 클라이언트(브라우저)가 `http://localhost:8080/index.html` 주소를 통해 접속을 하면 연결이 된다고 알고 있었다. <br>
그렇지만 위 사진에서는 Port가 51773부터 시작하여 1씩 늘어나면서 각 리소스마다 GET요청을 보낼 때 사용된다. 그렇다면 저 Port번호가 의미하는 것은 무엇인가? <br><br>

여기서 사용된 포트 번호는 클라이언트에서 서버로 요청을 보낼 때, 서버와의 통신을 식별하는 **임시 포트**이다. 이 포트는 일반적으로 클라이언트 측에서 동적으로 선택되고 이렇게 선택된 임시 포트는 **클라이언트가 서버에 연결되는 동안에만 사용**되며, 연결이 종료되면 다른 클라이언트나 동일한 클라이언트의 다른 요청을 위해 다시 사용 가능한 상태로 반환된다. <br><br> **따라서 동일한 클라이언트가 여러 요청을 보내더라도, 각 요청마다 새로운 임시 포트 번호가 선택될 수 있고, 동일한 클라이언트에서 여러 요청을 보낼 때 동일한 포트 번호가 재사용될 수도 있다!!** <br>(후자의 경우, 포트가 이미 해제되고 재사용 가능한 상태에 있는 경우에 발생 가능)

<br><br><br>

## 3. CDN(Content Delivery Network)
사실 나는 `GET /index.html HTTP/1.1` 이런식으로 요청이 오면 서버에서 html, css, img 등등 필요한 모든 자원들을 모아 HTTP에 실어서 브라우저에 보내는 줄 알았다...😅 <br>
하지만 HTTP Request Header를 한 줄씩 출력해보면서 각 리소스마다 GET 요청을 보낸다는 것을 알게 되었고, 웹페이지를 렌더링하는 데 필요한 css 파일, 이미지 같은 리소스들은 각각 클라이언트에게 GET 요청을 통해 전달받고 이러한 방식으로 웹 페이지의 모든 리소스를 받으면 브라우저에서 페이지가 완전히 렌더링된다는 것을 알게 되었다. <br><br>

🤔 그렇다면, 전달받은 html파일을 읽으면서 필요한 각각의 리소스들을 그때그때 GET 요청 보내는 것은 너무 비효율적인 것이 아닌가? <br>
🤯 만약 엄청 긴 html파일에 이미지가 무수히 많다면 GET 요청이 그만큼 길어질텐데 과부하가 발생하지 않을까? <br><br>

이와 같은 문제점들을 개선하기 위해 CDN이라는 콘텐츠 전송 기술을 사용할 수 있다. <br>
Content Delivery Network의 약자인 CDN은 서버와 사용자 사이의 물리적인 거리를 줄여 콘텐츠 로딩에 소요되는 시간을 최소화할 수 있다. CDN은 각 지역에 캐시 서버(PoP, Points of presence)를 분산 배치해, 근접한 사용자의 요청에 **원본 서버가 아닌 캐시 서버가 콘텐츠를 전달**한다. 캐시에 필요한 콘텐츠가 있는 경우 바로 전송하고 **만약 캐시에 없는 경우, CDN은 원본 서버로부터 콘텐츠를 가져와 캐시에 저장한 후 클라이언트에게 전송**한다. 대표적인 사례로 넷플릭스, 에어비앤비, NC소프트나 카카오게임즈 같은 온라인 게임 기업 또한 CDN을 사용한다고 한다.
