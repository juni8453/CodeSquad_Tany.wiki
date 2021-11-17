## 쓰레드의 I/O 블락킹에 대해

### `I/O 블락킹 (blocking)` 

- I는 Input, O는 Output 즉, 입출력을 의미한다. 
- 즉 I/O 블락킹이란, 쓰레드가 입출력 처리를 위해 기다리는 것을 말한다.
- 싱글, 멀티 쓰레드를 활용한 예제로 살펴보자.

```java
싱글 쓰레드 예제

import javax.swing.JOptionPane;

public class IOBlokingEx {
    public static void main(String[] args) {
        String input = JOptionPane.showInputDialog("아무 값이나 입력하세요.");
        System.out.println("입력하신 값은 " + input + "입니다.");

        for (int i = 10; i > 0; i--) {
            System.out.println(i);

            try {
                Thread.sleep(1000);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}

사용자가 입력하기 전까지는 10부터 1까지 세지 않는다.
입력을 받는 작업이 1번 작업이라고 한다면, 싱글 쓰레드에서는 1번 작업을 다 마쳐야 다음 작업으로 넘어갈 수 있기 때문이다.
```

```java

멀티 쓰레드 예제

import javax.swing.JOptionPane;

public class IOBlokingEx2 {
    public static void main(String[] args) {
        MultiThreadTest t1 = new MultiThreadTest();
        t1.start();

        String input = JOptionPane.showInputDialog("아무 값이나 입력하세요.");
        System.out.println("입력하신 값은 " + input + "입니다.");
    }
}

class MultiThreadTest extends Thread {
    @Override
    public void run() {
        for (int i = 10; i > 0; i--) {
            System.out.println(i);

            try {
                sleep(1000);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
}

멀티쓰레드를 활용해 사용자로부터 입력을 받는 부분과 화면에 숫자를 출력하는 부분을 두 개로 나누어 처리한다면
사용자가 입력을 마치지 않더라도 화면에 숫자가 출력되는 것을 확인할 수 있다.
즉, 싱글 쓰레드보다 보다 효율적으로 일 처리를 할 수 있게 된 것

```
---