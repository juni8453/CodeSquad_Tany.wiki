## Map Interface에 대해서

### Map이란 ?

- Map은 사전과 비슷하다. 즉, people이란 단어에 사람, baseball이란 단어에 야구라는 뜻이 부합되듯이 key, value라는 한 쌍을 갖는 자료형이다.
- Map은 List와 배열처럼 순차적으로 해당 요소 값을 구하지 않고 key를 통해 value를 얻는다.
  - baseball이란 단어의 뜻을 찾기 위해서 사전의 내용을 순차적으로 모두 검색하는 것이 아닌, baseball이라는 단어가 있는 곳 만을 펼쳐보는 것!

---

### 자주 사용하는 메소드

```java
테스트 코드 전체

import java.util.HashMap;

public class TestMap {
  public static void main(String args[]) {
    Map<String, String> map = new HashMap<>();
    map.put("people", "사람");
    map.put("baseball", "야구");

    System.out.println(map.get("people"));
    System.out.println(map.containsKey("people"));
    System.out.println(map.remove("people"));
    System.out.println(map.size());
  }
}
```

>put()
- key에 해당하는 value 값을 얻기 위해서는 다음과 같이 작성한다.

```java
System.out.println(map.get("people"));
이렇게 get 메소드를 활용하면 key를 집어넣어 그 key에 해당하는 value 값을 얻을 수 있다. 위 예제의 결과로 "사람"이라는 문자열을 출력할 것이다.
```

>containsKey()
- containsKey 메소드는 Map에 해당 키가 있는지를 조사하여 그 결과값을 리턴한다.
  - 값이 있다면 true, 없으면 false가 반환된다.

```java
System.out.println(map.containsKey("people"));
"people"이라는 key가 존재하므로 true가 출력된다.
```

>remove()
- remove 메소드는 Map의 항목을 삭제하는 메소드로 key값에 해당되는 아이템(key, value)을 삭제한 후 그 value 값을 리턴한다.

```java
System.out.println(map.remove("people"));
"people"에 해당되는 아이템 (people:사람)이 삭제된 후 "사람"이 출력될 것이다.
```

>size()
- size 메소드는 Map의 갯수를 리턴한다.
```java
System.out.println(map.size());
"people", "baseball" 두 값을 가지고 있다가 앞서 remove()에 의해 "people" 항목이 삭제되었으므로 1이 출력될 것이다.
```

+ 하루 일과동안 한 일
>* 오전 호눅스 자바 수업 (Map, 프로세스와 스레드)
>* 그동안 미션한다고 정리 못했던 키워드들 정리
>* 한글 시계 구현 시작 ~

+ 내일 할 일
>* 모각코 🤗 
>* 한글시계 ㅎㅎㅎ