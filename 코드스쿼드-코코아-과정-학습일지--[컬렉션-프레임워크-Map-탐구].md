## `Map Interface에 대해서`

### `Map`이란 ?

- Map은 사전과 비슷하다. people이란 단어에 사람, baseball이란 단어에 야구라는 뜻이 부합되듯 key, value라는 한 쌍을 갖는 자료형이다.
- Map은 List와 배열처럼 순차적으로 해당 요소 값을 구하지 않고 key를 통해 value를 얻는다.
  - 따라서 Map은 key의 중복을 허용하지 않고 value의 중복은 허용한다.
  - baseball이란 단어의 뜻을 찾기 위해서 사전의 내용을 순차적으로 모두 검색하는 것이 아닌, baseball이라는 단어가 있는 곳 만을 펼쳐보는 것!

---

### 자주 사용하는 메소드

```java
테스트 코드 전체
HashMap 클래스는 Map 컬렉션 클래스에서 가장 많이 사용되는 클래스 !

import java.util.HashMap;
import java.util.Map;
import java.util.Iterator;

public class MapEx {
    public static void main(String[] args) {
        Map<String, String> map = new HashMap<>();
        map.put("people", "사람");
        map.put("baseball", "야구");

        // 향상된 for문으로 map 데이터 꺼내기
        for (String key :
             map.keySet()) {
            System.out.println("key : " + key + " " + "value : " + map.get(key));
        }

        // Iterator로 map 데이터 꺼내기
        Iterator<String> keys = map.keySet().iterator();
        while(keys.hasNext()) {
            String key = keys.next();
            System.out.println("key : " + key + " " + "value : " + map.get(key));
        }

        System.out.println(map.get("people"));
        System.out.println(map.containsKey("people"));
        System.out.println(map.remove("people"));
        System.out.println(map.size());
    }
}

출력결과!
key : baseball value : 야구
key : people value : 사람
key : baseball value : 야구
key : people value : 사람
사람
true
사람
1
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

---
### `LinkedHashMap`과 `TreeMap`
- Map의 가장 큰 특징은 `순서에 의존하지 않고 key로 value를 가져오는데 있다.`
- 하지만 가끔 입력된 순서대로 데이터를 가져오고 싶은 경우와, 입력된 key에 의해 소트된 데이터를 가져오고 싶을 수도 있을 것이다.
  - 이런경우에 LinkedHashMap과 TreeMap을 사용하는 것이 유리하다.
  - `LinkedHashMap`은 입력된 순서대로 데이터가 출력되는 특징을 가지고 있다.
  - `TreeMap`은 입력된 key의 소트순으로 데이터가 출력되는 특징을 가지고 있다.
---

### `HashMap`과 `HashTable`의 정리 및 차이점
```java
두 클래스 모두 Map 인터페이스를 상속받아 사용하는 것이기 때문에 사용방법은 매우 유사하다.
다만 HashMap은 key에서 null을 허용하는 반면, HashTable은 허용하지 않는다.
```
1. `보조 해시 함수`
  - HashMap은 `보조 해시 함수`를 사용하기 때문에 보조 해시 함수를 사용하지 않는 HashTable에 비하여 `해시 충돌`이 덜 발생할 수 있어 상대적으로 성능상 이점이 있다.

2. `동기화`
  - HashMap의 경우 동기화를 지원하지 않는다. 
  - 그래서 Hashtable은 동기화 처리라는 비용 때문에 HashMap에 비해 더 느리다고 한다.
  - 그래도 현재는 멀티쓰레드 환경에서도 Hashtable 을 쓰기 보다는 HashMap을 다시 감싸서 Map m = Collections.synchronizedMap(new HashMap(...)); 과 같은 형태가 
    최근에는 더 선호.

#### 번외)
- Vector, HashTable과 같은 기존의 컬렉션은 가능한 ArrayList, HashMap으로 사용하는 것이 좋다고 하네요.. ㅎ 상위호환 개념?

+ 하루 일과동안 한 일
>* 오전 호눅스 자바 수업 (Map, 프로세스와 스레
***
드)
>* 그동안 미션한다고 정리 못했던 키워드들 정리
>* 한글 시계 구현 시작 ~

+ 내일 할 일
>* 모각코 🤗 
>* 한글시계 ㅎㅎㅎ