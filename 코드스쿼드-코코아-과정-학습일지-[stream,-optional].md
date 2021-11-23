## stream에 대해

### `stream` 

- 자바 8부터 추가된 기능으로 ***컬렉션, 배열등의 저장 요소를 하나씩 참조하며 람다형을 적용하며 반복적으로 처리할 수 있도록 도와주는 기능***
- stream은 주로 Collection, Arrays에서 쓰인다.
- 물론 File, Generators, Stream ranges, Patten 등에서도 사용할 수 있다.

### `stream`의 사용법
- 스트림의 구조는 스트림 생성, 중개 연산, 최종 연산의 3단계로 나눌 수 있다.
- 표기해보자면 `Collections와 같은 객체 집합` + `스트림생성()` + `중개연산()` + `최종연산()`;
- 중개 연산은 최종 연산 전에 파이프라인으로 연결해서 
- 최종 연산은 지연(lazy)되었던 모든 중개 연산들이 최종 연산 시에 모두 수행되는 것이다. 이렇게 최종 연산 시에 모든 요소를 소모한 해당 스트림은 더는 사용할 수 없게 된다.
- 중개 연산은 스트림을 전달받아 스트림을 반환하는데, 파이프 라인으로 연결해서 연속으로 연결해서 사용할 수 있다.
- 또한 중개 연산은 필터-맵(filter-map) 기반의 API를 사용함으로 지연(lazy) 연산을 통해 성능을 최적화할 수 있다. (즉 중개 연산 시 바로바로 계산하는게 아님)

  - 스트림 API에서 사용할 수 있는 대표적인 중개 연산
    1. 요소의 필터링 : `filter()`, `distinct()`
    2. 요소의 변환 : `map()`, `flatMap()`
    3. 요소의 제한 : `limit()`, `skip()`
    4. 요소의 연산 결과 확인 : `peek()`
    5. 요소의 정렬 : `sorted()`

  - 스트림 API에서 사용할 수 있는 대표적인 최종 연산
    1. 요소의 출력 : `forEach()` 
    2. 요소의 검색 : `findFirst()`, `findAny`
    3. 요소의 검사 : `anyMatch()`, `allMatch()`, `noneMatch()`
    4. 요소의 통계 : `count()`, `min()`, `max()`
    5. 요소의 연산 : `sum()`, `average()`
    6. 요소의 소모 : `reduce()`
    7. 요소의 수집 : `collect()` 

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
---

### 중개 연산 에졔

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

### 최종 연산 예제

```java
1. ForEach()

public class ForEach {
    public static void main(String[] args) {
        Stream<String> stream = Stream.of("넷", "둘", "셋", "하나");
        stream.forEach(s -> System.out.print(s + " "));
    }
}

출력 결과

넷 둘 셋 하나

자세한 설명 생략 

```

```java
2. reduce()

public class Reduce {
    public static void main(String[] args) {

        // reduce() 메소드는 첫 번째, 두 번째 요소로 연산을 수행한 뒤, 그 결과와 세 번째 요소를 가지고 또 연산을 수행한다.
        // 이런 식으로 해당 스트림의 모든 요소를 소모하여 연산을 수행하고, 그 결과를 반환한다.

        System.out.println("첫 번째 예제");
        Stream<Integer> numbers = Stream.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Optional<IntegeR> sum = numbers.reduce(Integer::sum); 와 동일한 식
        Optional<Integer> sum = numbers.reduce((x, y) -> x + y);

        // ifPresent() 메소드는 값이 있으면 주어진 람다식을 진행하고 없으면 아무 일도 하지 않는다.
        sum.ifPresent(s -> System.out.print("sum : " + s));
        System.out.println();

        System.out.println("두 번째 예제");
        // 초기 값 있는 reduce() identity 인자로 초기 값을 설정할 수 있다.
        IntStream numbers2 = IntStream.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        Integer sum2 = numbers2.reduce(10, (x, y) -> x + y);
        System.out.println("sum2 : " + sum2);

        System.out.println("세 번째 예제");
        // 병렬 처리
        IntStream number3 = IntStream.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        Integer sum3 = number3.parallel().reduce(0, (x, y) -> x + y);
        System.out.println("sum3 : " + sum3);

        System.out.println("네 번째 예제");
        IntStream number4 = IntStream.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        Integer sum4 = number4.parallel().reduce(0, (x, y) -> x - y);
        System.out.println("sum4 : " + sum4);
        
    }
}

출력 결과

첫 번째 예제
sum : 55

두 번째 예제
sum2 : 65

세 번째 예제
sum3 : 55

네 번째 예제
sum4 : -5


2-1. reduce() 다른 예제

public class StreamReducd {
    public static void main(String[] args) {
        String[] strArr =
                {"Inheritance", "Java", "Lambda", "stream",
                "OptionalDouble", "IntStream", "count", "sum"};

        Stream.of(strArr).forEach(System.out::println);

        // noneMatch() -> 모든 요소가 불일치할 때 true
        boolean noEmptyStr = Stream.of(strArr).noneMatch(s -> s.length() == 0);
        Optional<String> sWord = Stream.of(strArr)
                .filter(s -> s.charAt(0) == 'a').findFirst();

        Optional<String> eWord = Stream.of(strArr)
                .filter(e -> e.charAt(0) == 's').findFirst();

        System.out.println("noEmptyStr = " + noEmptyStr);

        // Optional을 반환받는 참조변수 sWord의 람다식 결과에 일치하는 것이 없음 -> 코드가 동작하지 않는다.
        // 따라서 sWord는 get() 메소드로 꺼내올 수 없다. NoSuchElementException 예외 발생
//        System.out.println(sWord.get());
        sWord.ifPresent(s -> System.out.println(sWord));
        System.out.println(eWord.get());
        eWord.ifPresent(e -> System.out.println(eWord));

        // Stream<String[]>을 IntStream으로 변환
        IntStream intStream1 = Stream.of(strArr).mapToInt(String::length);
        IntStream intStream2 = Stream.of(strArr).mapToInt(String::length);
        IntStream intStream3 = Stream.of(strArr).mapToInt(s -> s.length());
        IntStream intStream4 = Stream.of(strArr).mapToInt(s -> s.length());

        int count = intStream1.reduce(0, (x, y) -> x + 1);
        int sum   = intStream2.reduce(0, (x, y) -> x + y);

        System.out.println("count : " + count);
        System.out.println("sum : " + sum);

        OptionalInt max = intStream3.reduce(Integer::max);
        OptionalInt min = intStream4.reduce(Integer::min);

        // Optional 객체에서 값을 가져올 때 get() 메소드 사용
        System.out.println("max : " + max.getAsInt());
        System.out.println("min : " + min.getAsInt());
    }
}

출력 결과

Inheritance
Java
Lambda
stream
OptionalDouble
IntStream
count
sum
noEmptyStr = true
stream
Optional[stream]
count : 8
sum : 58
max : 14
min : 3
```

```java
3. FindFirst()

public class FindFirst {
    public static void main(String[] args) {
        IntStream stream1 = IntStream.of(4, 2, 7, 3, 5, 1, 6);
        IntStream stream2 = IntStream.of(4, 2, 7, 3, 5, 1, 6);

        OptionalInt result1 = stream1.sorted().findFirst();
        System.out.println(result1.getAsInt());

        OptionalInt result2 = stream2.sorted().findFirst();;
        System.out.println(result2.getAsInt());
    }
}

출력 결과

1
1

findFirst()와 findAny() 메소드는 해당 스트림에서 첫 번째 요소를 참조하는 Optional 객체를 반환하는데, 두 메소드 모두 비어 있는 스트림에서는 비어있는 Optional 객체를 반환한다.

위의 예제에서 볼 수 있듯이 두 메소드의 결과는 같게 출력된다.
하지만 병렬 스트림인 경우에는 findAny() 메소드를 사용해야만 정확한 연산 결과를 반환할 수 있다 ! (병렬 처리는 parallel() 사용한 것을 뜻함)

findFirst()는 여러 요소가 조건에 부합해도 Stream의 순서를 고려하여 가장 앞에 있는 요소를 리턴한다.

반면에 findAny()는 Multi thread에서 Stream을 처리할 때 가장 먼저 찾은 요소를 리턴한다. 따라서 Stream의 뒤쪽에 있는 element가 리턴될 수 있다.

```

```java
4. AllMatch(), AnyMatch(), NoneMatch()

public class Match {
    public static void main(String[] args) {
        IntStream stream1 = IntStream.of(30, 90, 70, 10);
        IntStream stream2 = IntStream.of(30, 90, 70, 10);

        System.out.println(stream1.anyMatch(s -> s > 80));
        System.out.println(stream2.allMatch(s -> s > 80));
        System.out.println(stream3.noneMatch(s -> s > 100));
    }
}


출력 결과

true
false
true

anyMatch() : 해당 스트림의 일부 요소가 특정 조건을 만족할 경우에 true를 반환함.
allMatch() : 해당 스트림의 모든 요소가 특정 조건을 만족할 경우에 true를 반환함.
noneMatch() : 해당 스트림의 모든 요소가 특정 조건을 만족하지 않을 경우에 true를 반환함.

```

```java
5. Count(), Max(), Min()

public class CountMinMax {
    public static void main(String[] args) {
        IntStream stream1 = IntStream.of(30, 90, 70, 10);
        IntStream stream2 = IntStream.of(30, 90, 70, 10);
        IntStream stream3 = IntStream.of(30, 90, 70, 10);

        System.out.println(stream1.count());

        // max(), min()은 Optional 객체를 얻기 때문에 get() 사용해서 값 출력
        System.out.println(stream2.max().getAsInt());
        System.out.println(stream3.min().getAsInt());
    }
}

출력 결과

4
90
10

```

```java
6. Sum(), Average()

public class SumAverage {
    public static void main(String[] args) {
        IntStream stream1 = IntStream.of(30, 90, 70, 10);
        DoubleStream stream2 = DoubleStream.of(30.3, 90, 9, 70.7, 10.1);

        System.out.println(stream1.sum());

        // average() 메소드는 Optional 객체를 반환하기 때문에 get() 사용
        System.out.println(stream2.average().getAsDouble());
    }
}

출력 결과

200
42.019999999999996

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