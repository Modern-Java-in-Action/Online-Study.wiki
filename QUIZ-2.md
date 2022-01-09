# 람다 표현식 , 익명 클래스 , 내부 클래스 지역 변수 참조


## 1.

```java
    private static void run(){
        int baseNumber = 10;

        // 람다 표현식 지역 변수 참조
        IntConsumer printInt = (i) -> {
            System.out.println("람다 표현식 지역 변수 참조 : " + (i + baseNumber));
        };
        printInt.accept(10);


        // 익명 클래스에서 지역 변수 참조
        Consumer<Integer> test2 = new Consumer<Integer>() {
            @Override
            public void accept(Integer integer) {
                System.out.println("익명 클래스에서 지역 변수 참조 : " + (integer + baseNumber));
            }
        };
        test2.accept(10);

        // 내부 클래스에서 지역 변수 참조
        class LocalClass{
            void printBaseNumber(int value){
                System.out.println("내부(로컬) 클래스에서 지역 변수 참조 : " + (value + baseNumber));
            }
        }
        LocalClass test3 = new LocalClass();
        test3.printBaseNumber(10);
    }
```

## 2.

```java
    private static void run(){
        int baseNumber = 10;

        // 람다 표현식 지역 변수 참조
        IntConsumer printInt = (i) -> {
            int baseNumber = 90;
            System.out.println("람다 표현식 지역 변수 참조 : " + (i + baseNumber));
        };
        printInt.accept(10);


        // 익명 클래스에서 지역 변수 참조
        Consumer<Integer> test2 = new Consumer<Integer>() {
            @Override
            public void accept(Integer integer) {
                int baseNumber = 90;
                System.out.println("익명 클래스에서 지역 변수 참조 : " + (integer + baseNumber));
            }
        };
        test2.accept(10);

        // 내부 클래스에서 지역 변수 참조
        class LocalClass{
            void printBaseNumber(int value){
                int baseNumber = 90;
                System.out.println("내부(로컬) 클래스에서 지역 변수 참조 : " + (value + baseNumber));
            }
        }
        LocalClass test3 = new LocalClass();
        test3.printBaseNumber(10);
    }
```

- 실행 결과는??


# **예제** [출처](https://jeong-pro.tistory.com/212)
```java
    List<List<String>> persons = Arrays.asList(
        Arrays.asList("김프로,축구:농구:야구,구기종목 좋아요".split(",")),
        Arrays.asList("정프로,개발:당구:족구,개발하는데 뛰긴 싫어".split(",")),
        Arrays.asList("앙몬드,피아노, 죠르디가 좋아요 좋아좋아너무좋아".split(",")),
        Arrays.asList("죠르디,스포츠댄스:개발,개발하는 죠르디".split(","))
    );
```

- **취미별 인원 수**

```java
Map<String, Integer> result = new HashMap<>();

persons.stream()
        .flatMap(member -> Arrays.stream(member.get(1).split(":")))
        .forEach(hobby -> result.merge(hobby , 1 , (oldValue , newValue) -> ++oldValue));

result.entrySet().forEach(entry-> System.out.println(entry.getKey() + " " + entry.getValue()));

//		스포츠댄스 1
//		족구 1
//		당구 1
//		개발 2
//		야구 1
//		피아노 1
//		농구 1
//		축구 1
```

- ✋ **Map의 merge**

```java
    default V merge(K key, V value, BiFunction<? super V, ? super V, ? extends V> remappingFunction) {
        Objects.requireNonNull(remappingFunction);
        Objects.requireNonNull(value);
        V oldValue = get(key);
        V newValue = (oldValue == null) ? value :
                   remappingFunction.apply(oldValue, value);
        if (newValue == null) {
            remove(key);
        } else {
            put(key, newValue);
        }
        return newValue;
    }
```

- **취미별 정씨 성을 갖는 멤버 수**

```java
    Map<String, Integer> result = new HashMap<>(); 
    persons.stream()
            .filter(member-> member.get(0).startsWith("정"))
            .flatMap(member -> Arrays.stream(member.get(1).split(":")))
            .forEach(hobby -> result.merge(hobby, 1, (oldValue, newValue) -> ++oldValue));
    
    result.entrySet().forEach(entry-> System.out.println(entry.getKey() + " " + entry.getValue()));

//		족구 1
//		당구 1
//		개발 1
```

- **소개 내용에 '좋아'가 몇 번 등장하는지 구하라**

```java
    final String word = "좋아"; 
    int result = persons.stream()
                        .map(member -> countFindString(member.get(2), word))
                        .reduce(0, Integer::sum); 
    System.out.println(word + " " + result);


private static int countFindString(String source , String target) {
    int idx = source.indexOf(target);
    if(idx == -1) {
        return 0;
    }
    else {
        return 1 + countFindString(source.substring(idx + 1) , target);
    }
}

// 좋아 5
```

# [자바 8 Stream API 사용 시 주의사항](https://hamait.tistory.com/547)
