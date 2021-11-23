## stream collect에 대해

### `stream`의 최종 연산 `collect`
- `collect()` 메소드는 인수로 전달되는 `Collectors 객체`에 구현된 방법대로 스트림의 요소를 수집한다.
- 또한, `Collectors 클래스`에는 미리 정의된 다양한 방법이 클래스 메소드로 정의되어 있다.
- 이 외에도 사용자가 직접 `Collector 인터페이스를 구현`하여 자신만의 수집 방법을 정의할 수도 있다.
 
#### 스트림 요소의 수집 용도별 사용할 수 있는 `Collectors 메소드`
 
1. 스트림을 배열이나 컬렉션으로 변환 : `toArray()`, `toCollection()`, `toList()`, `toSet()`, `toMap()`
2. 요소의 통계와 연산 메소드와 같은 동작을 수행 : `counting()`, `maxBy()`, `minBy()`, `summingInt()`, `averagingInt()` 등
3. 요소의 소모와 같은 동작을 수행 : `reducing()`, `joining()`
4. 요소의 그룹화와 분할 : `groupingBy()`, `partitioningBy()`
  


