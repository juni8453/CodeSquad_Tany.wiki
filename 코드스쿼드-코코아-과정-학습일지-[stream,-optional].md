## stream에 대해

### `stream` 

- 자바 8부터 추가된 기능으로 ***컬렉션, 배열등의 저장 요소를 하나씩 참조하며 람다형을 적용하며 반복적으로 처리할 수 있도록 도와주는 기능***
- stream은 주로 Collection, Arrays에서 쓰인다.
- 물론 File, Generators, Stream ranges, Patten 등에서도 사용할 수 있다.

### `stream`의 사용법
- 스트림의 구조는 스트림 생성, 중개 연산, 최종 연산의 3단계로 나눌 수 있다.
- 표기해보자면 `Collections와 같은 객체 집합` + `스트림생성()` + `중개연산()` + `최종연산()`;
  - 스트림 API에서 사용할 수 있는 대표적인 중개 연산
    1. 스트림 필터링 : `filter()`, `distinct()`
    2. 스트림 변환 : `map()`, `flatMap()`
    3. 스트림 제한 : `limit()`, `skip()`
    4. 스트림 연산 결과 확인 : `peek()`
    5. 스트림 정렬 : `sorted()`

``` java
스트림 생성 예제 코드

List<String> names = Arrays.asList("jeong", "pro", "jdk", "java");
Double[] dArray = {3.1, 3.2, 3.3};

// Collection에서 스트림 생성
names.stream();

// 배열로 스트림 생성
Arrays.stream(dArray);

// 스트림 직접 생성
Stream<Integer> str = Stream.of(1,2);
```

```java
중개 연산 예제 코드

1. Filter

public class Filter {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("a1", "a2", "b1", "b2", "c2", "c1", "c3");

        // 스트림 직접 생성
        Stream<String> stream1 = list.stream();
        Stream<String> filtered1 = stream1.filter(s -> s.contains("1"));
        filtered1.forEach(System.out::println);

        // 한 줄로 합칠 수도 있다.
        Stream<String> stream1 = list.stream();
        stream1.filter(s -> s.contains("1")).forEach(System.out::println);

        // 스트림은 일회용이므로 다시 사용하기 위해 생성
        Stream<String> stream2 = list.stream();
        Stream<String> filtered2 = stream2.filter(s -> s.startsWith("c"));
        filtered2.forEach(System.out::println);
    }
}

출력결과
a1
b1
c1
c2
c1
c3

스트림을 생성하고 filter 중간연산을 이용해 1이 들어있는 요소를 뽑고, 다시 스트림을 생성해서 "c"로 시작하는 요소를 뽑아준다.


1-1. Distinct

public class Distinct {
    public static void main(String[] args) {

        List<Integer> list = Arrays.asList(1, 1, 3, 4, 5, 6, 6, 7);

        // 스트림 직접 생성
        Stream<Integer> stream1 = list.stream();
        stream1.distinct().forEach(s -> System.out.print(s + " "));
        System.out.println();
        
        // 위 코드처럼 Stream<Integer> 객체를 만들어도 되지만 오토박싱, 오토 언박싱 개념에서 봤을 때, IntStream을 사용하는게 더 효율적이다.
        IntStream stream2 = IntStream.of(7, 5, 5, 2, 1, 2, 3, 5, 4, 6);
        stream2.distinct().forEach(s -> System.out.print(s + " "));
        System.out.println();
    }
}

출력 결과
1 3 4 5 6 7 
7 5 2 1 3 4 6 

distinct()는 중복 요소를 제외시켜준다.
```

```java
중간 연산 예제 코드

2. Map

import java.util.Arrays;
import java.util.List;
import java.util.stream.Stream;

public class Map {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("a1", "a2", "b1", "b2", "c2", "c1", "c3");
        List<String> list2 = Arrays.asList("HTML", "CSS", "JAVA", "JAVASCRIPT");

        System.out.println("첫 번째 예제");

        // 스트림 생성
        Stream<String> stream1 = list.stream();
        Stream<String> map = stream1.map(s -> s.toUpperCase());
        map.forEach(System.out::println);

        // 한 줄로 작성할 수 있다.
        // stream1.map(s -> s.toUpperCase()).forEach(System.out::println);

        System.out.println("두 번째 예제");

        // 스트림 생성
        Stream<String> stream2 = list2.stream();
        Stream<Integer> map2 = stream2.map(s -> s.length());
        map2.forEach(System.out::println);

        // 한 줄로 작성할 수 있다.
        // stream2.map(s -> s.length()).forEach(System.out::println);

        System.out.println("세 번째 예제");

        // 스트림 직접 생성
        Stream<String> strArr = Stream.of("I study hard", "You study JAVA", "I am hungry");
        strArr.flatMap(s -> Stream.of(s.split(" +"))).forEach(System.out::println);
        
    }
}


출력 결과
첫 번째 예제
A1
A2
B1
B2
C2
C1
C3
두 번째 예제
4
3
4
10
세 번째 예제
I
study
hard
You
study
JAVA
I
am
hungry

Map은 각각 item을 변경하여 새로운 컨텐츠를 생성한다. 


2-1. Map (타입 변환 예제)

public class Map2 {
    public static void main(String[] args) {
        File[] fileArr = { new File("Ex1.java"), new File("Ex1.bak"),
                new File("Ex2.java"), new File("Ex1"), new File("Ex1.txt")
        };

        Stream<File> fileStream = Stream.of(fileArr);

        // map() 중개 연산을 이용해서 Stream<File> -> Stream<String>으로 변환
        Stream<String> filenameString = fileStream.map(f -> f.getName());
        filenameString.forEach(System.out::println);

        // 위의 코드를 여러 중개 연산 조건들을 걸고 최종 연산 forEach 까지 이어서 쓰기
        fileStream = Stream.of(fileArr);                 
        fileStream.map(f -> f.getName())
                .filter(f -> f.indexOf('.') != -1)             // 확장자가 없는 것은 제외
                .map(f -> f.substring(f.indexOf('.') + 1))     // 확장자만 추출
                .map(f -> f.toUpperCase())                     // 모두 대문자로 변환 
                .distinct()
                .forEach(System.out::println);

        System.out.println();
    }
}

출력 결과

Ex1.java
Ex1.bak
Ex2.java
Ex1
Ex1.txt
JAVA
BAK
TXT

map()을 이용해서 File 타입을 String 타입으로 바꾼 예제이다.

2-2. FlatMap

import java.util.Arrays;
import java.util.stream.Stream;

public class FlatMap {
    public static void main(String[] args) {
        String[][] arrays = new String[][] {
                {"a1", "a2", "a3"},
                {"b1", "b2", "b3"},
                {"c1", "c2", "c3"}
        };
        
        Stream<String[]> stream1 = Arrays.stream(arrays);
        Stream<String> stream2 = stream1.flatMap(s -> Arrays.stream(s));
        stream2.forEach(System.out::println);

        // 한 줄로 바꿔쓰기
        // Stream<String[]> stream1 = Arrays.stream(arrays);
        // stream1.flatMap(s -> Arrays.stream(s)).forEach(System.out::println);

        // 이렇게 써도 가능!
//        Stream<String[]> strArr = Stream.of(
//                new String[]{"a1", "a2", "a3"},
//                new String[]{"b1", "b2", "b3"},
//                new String[]{"c1", "c2", "c3"});
//
//        strArr.flatMap(s -> Arrays.stream(s)).forEach(System.out::println);
    }
}


출력 결과
a1
a2
a3
b1
b2
b3
c1
c2
c3

FlatMap은 여러 개의 스트림을 한 개의 스트림으로 합쳐준다.

```

```java
중간 연산 예제 코드

3. Limit(), Skip()
public class Limit {
    public static void main(String[] args) {

        IntStream stream1 = IntStream.range(0, 10);
        IntStream stream2 = IntStream.range(0, 10);
        IntStream stream3 = IntStream.range(0, 10);

        stream1.skip(4).forEach(s -> System.out.print(s + " "));
        System.out.println();

        stream2.limit(5).forEach(s -> System.out.print(s + " "));
        System.out.println();

        stream3.skip(3).limit(5).forEach(s -> System.out.print(s + " "));
    }
}

출력 결과
4 5 6 7 8 9 
0 1 2 3 4 
3 4 5 6 7 

skip()은 요소를 건너뛰는 메소드, limit()는 요소의 갯수를 제한하는 메소드이다.

```

```java
중간 연산 예제 코드

4. Sorted()

public class Sorted {
    public static void main(String[] args) {
        System.out.println("첫 번째 예제");

        Stream<String> stream1 = Stream.of("JAVA", "HTML", "JAVASCRIPT", "CSS");
        Stream<String> stream2 = Stream.of("JAVA", "HTML", "JAVASCRIPT", "CSS");

        stream1.sorted().forEach(s -> System.out.print(s + " "));
        System.out.println();

        stream2.sorted(Comparator.reverseOrder())
                .forEach(s -> System.out.print(s + " "));

        System.out.println("두 번째 예제");

        List<String> list = Arrays.asList("JAVA", "KOTLIN", "RUBY", "SMALLTALK");
        System.out.println("sorted : ");
        list.stream().sorted().forEach(System.out::println);

        System.out.println("reversed :");
        list.stream().sorted(Comparator.reverseOrder()).forEach(System.out::println);
    }
}

출력 결과

첫 번째 예제
CSS HTML JAVA JAVASCRIPT 
JAVASCRIPT
JAVA
HTML
CSS

두 번째 예제
sorted : 
JAVA
KOTLIN
RUBY
SMALLTALK
reversed :
SMALLTALK
RUBY
KOTLIN
JAVA

sorted()은 요소의 정렬을 도와주는 메소드이다.
sorted()는 parameter가 없기 때문에 이를 사용하려면 정렬하려는 객체가 Comparable 인터페이스를 구현하고 있어야 사용이 가능하다.
여기서는 String이 기본적으로 Comparable을 구현하고 있기 떄문에 정상적으로 동작한다.

```

```java
4-1. Sorted(Comparator)

public class StreamComparator {
    public static void main(String[] args) {
        Stream<Student> studentStream = Stream.of(
                new Student("이자바", 3, 300),
                new Student("김자바", 1, 200),
                new Student("안자바", 2, 100),
                new Student("박자바", 2, 150),
                new Student("소자바", 1, 200),
                new Student("나자바", 3, 290),
                new Student("감자바", 3, 180)
        );

        studentStream.sorted(Comparator.comparing(Student::getBan)
                .thenComparing(Student::getTotalScore)
                        .thenComparing(Comparator.reverseOrder()))
                .forEach(System.out::println);
//                .forEach(s -> System.out.println(s + " "));

    }
}

// Comparable<T> 인터페이스 구현
// 기본적으로 sorted를 사용하려면 정렬하려는 객체에 Comparable 인터페이스가 구현되있어야 한다.

class Student implements Comparable<Student> {
    String name;
    int ban;
    int totalScore;

    Student(String name, int ban, int totalScore) {
        this.name = name;
        this.ban = ban;
        this.totalScore = totalScore;
    }

    String getName() {return name;}
    int getBan() {return ban;}
    int getTotalScore() {return totalScore;}

    public String toString() {
        return String.format("[%s, %d, %d]", name, ban, totalScore);
    }

    @Override
    public int compareTo(Student s) {
        return 0;
    }
}

출력 결과

[김자바, 1, 200]
[소자바, 1, 200]
[안자바, 2, 100]
[박자바, 2, 150]
[감자바, 3, 180]
[나자바, 3, 290]
[이자바, 3, 300]

String이나 Integer와 같은 클래스는 내부에 Comparable 인터페이스를 구현하고 있기 때문에 따로 구현하지 않아도 되지만,
커스텀 클래스는 (여기서는 Student) 구현을 해줘야 Comparator 클래스를 사용할 수 있다.
정렬 기준이 두 개 이상이라면 .thenComparing()을 붙여서 사용하자.

```

```java
public class Peek {
    public static void main(String[] args) {
        int[] intArr = {5, 4, 3, 2, 1};

        System.out.println("[peek()를 마지막에 호출한 경우]");
        Arrays.stream(intArr)
                .filter(a -> a % 2 == 0)
                .peek(n -> System.out.println(n));    // 최종 연산 메서드가 아니기 때문에 동작하지 않음

        System.out.println("[최종 처리 메소드를 마지막에 호출한 경우]");
        int total = Arrays.stream(intArr)
                .filter(a -> a % 2 == 0)
                .peek(n -> System.out.println(n))   
                .sum();                              // sum() 최종 연산 메서드이기 때문에 동작
        System.out.println("총합: " + total);

        System.out.println("[forEach를 마지막에 호출한 경우]");
        Arrays.stream(intArr)
                .filter(a -> a % 2 == 0)
                .forEach(n -> System.out.println(n)); // forEach() 또한 최종 메소드로 동작함
    }
}

출력 결과

[peek()를 마지막에 호출한 경우]
[최종 처리 메소드를 마지막에 호출한 경우]
4
2
총합: 6
[forEach를 마지막에 호출한 경우]
4
2

peek() 메소드는 중개 연산 메소드 주로 개발자가 디버깅을 하는데 사용한다.
최종 연산 메소드가 아니기 때문에 peek()로 끝나는 코드는 동작하지 않는다.
즉, sum(), forEach() 등과 같은 최종 연산 메소드로 끝내야만 코드가 정상 작동한다.

```
---

### `Optional<T>`
- Optional<T>는 ***T타입의 객체'를 감싸는 래퍼 클래스이다.*** 즉 Optional 타입의 객체에는 모든 타입의 객체를 다 담을 수 있다.
- 최종 연산의 결과를 반환할 때, Optional을 이용하면 null 체크를 위한 If문 없이도 `NullPointerException`이 발생하지 않는 보다 안전하고 간결한 코드를 작성할 수 있다.

### `Optional<T>` 객체 생성, 초기화
- 객체를 생성할 땐 of()와 ofNullable()을 사용한다. (참조변수 값이 null일 가능성이 있다면 of() 대신 ofNullable()을 사용)
- 초기화 할 땐 null로 초기화 하기 보다는, 빈 객체로 초기화 하자.
```java
Optional<T> 객체 생성 및 초기화 예제 코드

// 객체 생성
String str = "abc"
Optional optVal = Optional.of(str);
Optional optVal = Optional.of("abc");
Optional optVal = Optional.of(new String("abc"));

// 만약 참조변수 값이 null일 가능성이 있다면 ?
Optional optVal = Optional.ofNullable(null);

// Optional<T> 타입의 참조변수를 기본 값으로 초기화
Optional<String> optVal = null;    // 권장하지 않는 방법
Optional<String> optVal = Optional.<String>empty();
Optional<String> optVal = Optional.empty(); // 지네릭 생략 가능
```

### `Optional<T>` 객체 생성, 초기화
- Optional에 저장된 값을 가져올 땐 get()을 사용한다.
- 값이 null일 때는 `NoSuchElementException`이 발생하기 떄문에 orElse()로 대채할 값을 지정할 수 있다.
```java
int result1 = Optional.of("123")
                .filter(x -> x.length() > 0)
                .map(Integer::parseInt)
                .orElse(-1);    // 값이 null 일 때, NoSuchElementException 발생 > 이를 대비하여 orElse()로 대체 값 지정

```

```java
Optional<T> 사용 예제

public class StreamOptional {
    public static void main(String[] args) {
        Optional<String> optStr = Optional.of("abcde");         // Optional.of() 사용해서 값 삽입
        Optional<Integer> optInt = optStr.map(s -> s.length()); // map() 이용해서 String > Integer 변환 > length 추출
        System.out.println("optStr = " + optStr.get());
        System.out.println("optInt = " + optInt.get());

        int result1 = Optional.of("123")
                .filter(x -> x.length() > 0)
                .map(Integer::parseInt)
                .orElse(-1);    // 값이 null 일 때, NoSuchElementException 발생 > 이를 대비하여 orElse()로 대체 값 지정

        int result2 = Optional.of("")
                .filter(x -> x.length() > 0)
                .map(Integer::parseInt)
                .orElse(-1);

        System.out.println("result1 = " + result1);
        System.out.println("result2 = " + result2);

        // ifPresent()는 void 이기 때문에 return 받는 변수가 있으면 안된다.
//        int result3 = Optional.of("456")
//                .map(Integer::parseInt)
//                .ifPresent(x -> System.out.printf("result3 = %d%n", x));

        Optional.of("456")
                .map(Integer::parseInt)
                .ifPresent(x -> System.out.printf("result3 = %d%n", x));

        OptionalInt optionalInt1 = OptionalInt.of(0);   // 0 저장
        OptionalInt optionalInt2 = OptionalInt.empty(); // 빈 객체 생성

        System.out.println(optionalInt1.isPresent());
        System.out.println(optionalInt2.isPresent());

        System.out.println(optionalInt1.getAsInt());
//        System.out.println(optionalInt2.getAsInt()); 빈 객체기 때문에 NoSuchElementException 발생
        
        System.out.println("optionalInt1 = " + optionalInt1);
        System.out.println("optionalInt2 = " + optionalInt2);
        System.out.println("optionalInt1 와 optional2 는 같은가 ? " + optionalInt1.equals(optionalInt2));

    }
}

```