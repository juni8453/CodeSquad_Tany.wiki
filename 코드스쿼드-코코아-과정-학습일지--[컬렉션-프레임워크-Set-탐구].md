## Set Interface에 대해서

### Set이란 ?

- Set 인터페이스를 구현한 모든 Set 컬렉션 클래스는 다음과 같은 특징을 가진다.
  - 요소의 저장 순서를 유지하지 않는다.
    - 따라서 List 처럼 인덱스로 값을 가져올 수 없고 향상된 for문이나 Iterator를 통해 값을 가져와야 한다.

  - 같은 요소의 ***중복 저장을 허용하지 않는다.***

- 대표적인 Set 컬렉션 클래스에 속하는 클래스는 ?
  - HashSet<E>
  - TreeSet<E>

---

### 자주 사용하는 메소드

```java
테스트 코드 전체
HashSet 클래스는 Set 컬렉션 클래스에서 가장 많이 사용되는 클래스 !

import java.util.HashSet;
import java.util.Set;

public class SetEx {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();

        set.add("apple");
        set.add("banana");
        set.add("kiwi");
        set.remove("apple");

        // Iterator로 내부 데이터 출력
        Iterator<String> iter = set.iterator();
        while(itre.hasNext()) {
          System.out.println("iterator : " + iter.next());
        }

        // 향상된 for문으로 내부 데이터 출력
        for (String str :
             set) {
            System.out.print(str + " ");
        }
        System.out.println();

        // toString()으로 내부 데이터 출력
        System.out.println(set.toString());

        // contains()로 값 확인 (boolean 형태로 출력)
        System.out.println(set.contains("banana"));
        System.out.println(set.contains("hi"));
        
        // size()로 데이터 크기 출력
        System.out.println(set.size());
    }
}

출력 결과 !
iterator : banana
iterator : kiwi
banana kiwi 
[banana, kiwi]
true
false
2

```

>add()
- Set 객체의 제네릭스 타입에 맞는 타입의 데이터를 추가한다.
- 중복 값은 허용되지 않기 때문에 중복된 값을 add() 할 경우 실행은 되지만 객체에 삽입되지 않는다.

```java
set.add("apple");
set.add("apple"); 
set.add("banana");
set.add("kiwi");
중복된 값이 있다면 하나만 객체에 삽입된다.
```

>contains()
- contains() 매소드는 값의 존재 유무를 확인하는 메소드이다.
  - 값이 있다면 true, 없으면 false가 반환된다.

```java
System.out.println(set.contains("apple"));
System.out.println(set.contains("melon"));
"apple"은 객체 내에 존재하므로 true, "melon"은 없으므로 false가 출력 될 것이다.
```

>remove()
- remove 메소드는 객체 내부의 값을 삭제하는 메소드이다.
```java
set.remove("apple");
"apple"에 해당하는 값이 삭제된다.
```

>size()
- size 메소드는 Set의 갯수를 리턴한다.
```java
System.out.println(set.size());
현재 테스트 코드에서는 "apple"이 삭제됬으므로 2가 출력 될 것이다.
```

---
