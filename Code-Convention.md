## ☑️ 기본 코드 컨벤션

> ### 🐫 함수명, 변수명은 카멜케이스로 작성합니다.
<br/>

> ### 주석은 설명하려는 구문에 맞춰 들여쓰기 합니다.

```jsx
// Good
function someFunction() {
  ...

  // statement에 관한 주석
  statements
}
```
<br/>

> ### 연산자 사이에는 공백을 추가하여 가독성을 높입니다.

```jsx
a+b+c+d // bad
a + b + c + d // good
```
<br/>

> ### 콤마 다음에 값이 올 경우 공백을 추가하여 가독성을 높입니다.

```jsx
var arr = [1,2,3,4]; // bad
var arr = [1, 2, 3, 4]; // good
```
<br/>


## ☑️ 변수명 컨밴션

> ### 1년 뒤에 봤을 때에 바로 이해가 가능한 이름으로 짓습니다.
<br/>

> ### Boolean 은 **~is + 형용사**로 작성하며 **긍정상태**로 나타냅니다.

```java
boolean isRun; // bad (동사)
boolean isDelete; // bad (동사)
boolean isActive; // good (형용사)
boolean isDeleted; // good (형용사)
boolean isAvailable; // good (형용사)

boolean isNotReady; // bad
boolean isReady; // good
```
<br/>

> ### 앤티티의 **suffix**로 **Entity**를 붙이는 것을 권장합니다.

```java
User // bad
UserEntity // good

Order // bad
OrderEntity // good
```

<br/>

> ### for, by, of, with 등으로 **의미를 추가**하는 것을 권장합니다. 

```java
[Entity] + [전치사] + [의미 또는 목적]

for: 목적을 나타냄 (e.g., 특정 작업을 위해 사용되는 경우)
by: 생성 또는 처리 방식을 나타냄 (e.g., 필터링 또는 특정 기준에 의해 생성된 데이터)
of: 소유나 관계를 나타냄 (e.g., 특정 엔티티나 컨텍스트에 속하는 데이터)
with: 특징이나 추가 조건을 나타냄 (e.g., 특정 속성이나 조건을 포함하는 데이터)

tempEntityForSave // 저장을 하기위한 인스턴스

tempEntityForFilter // 필터링을 하기 위한 ~
tempEntityByFilter // 필터링을 거친 ~

tempEntityForCheck // 체크를 위한 ~
tempDataForValidation // 유효성 검사를 하기 위한 ~

tempEntityOfUser // 특정 사용자와 관련된 ~
tempDataOfCustomer // 특정 고객과 연결된 ~

tempEntityWithStatus // 특정 상태를 가진 ~
tempDataWithAttributes // 특정 속성을 포함한 ~
```
<br/>

> ### 복수형 등 **가변적인 suffix 는 지양**하고, List / Map / Set 등 **제네릭 클래스명으로 작성**합니다.

```java
game -> games / fly -> flies / woman -> women (X)

List<TempEntity> tempEntityList = tempRepository.findAll();
List<TempEntity> tempEntityListForFiltering // 필터링을 목적으로 생성한 리스트
List<TempEntity> tempEntityListForFilteringStoreName // 스토어명 필터링을 목적으로 생성한 리스트
List<TempEntity> tempEntityListByFiltering // 필터링 한 리스트
List<TempEntity> tempEntityListByFilteringStoreName // 스토어명으로 필터링 한 리스트
List<TempEntity> tempEntityListByFilteringForSorting // 필터링 한 리스트이며 정렬 예정
```
<br/>

> ### 변수명 뒤에 `제네릭 클래스명을 작성`하는 것을 권장합니다.
> 하지만 변수명에서 `타입을 유추 가능한 경우` 타입을 `생략`할 수 있습니다.

```java
// 변수명 뒤에 제네릭 클래스명 작성
Page<TempEntity> tempEntityPage = tempRepository.findAll();

// String, int, Integer와 같은 기본형, 래퍼형, String은
// 변수명에서 타입을 유추 가능한 경우 타입 생략
String storeName = "왕가탕후루";               
int maxCount = 99;                                   
Integer maxCount = 99;

// 변수명에서 타입을 유추하기 어려운 경우 타입 붙이기
String maxCount = "99"; (X)
String maxCountStr = "99"; (O)
String maxCountString = "99"; (O)

// 래퍼형, String을 타입으로 쓰는 제네릭의 경우
// 변수명에서 타입을 유추 가능한 경우 타입 생략
List<String> jsonList;                                
List<Integer> workCountList;                              
Set<String> fruitSet;
```

<br/>

> ### 제네릭 안에 제네릭이 있는 경우 **내부에서 외부 순서**로 작성

```java
List<Map<String, Object>> jsonMapList;                   
List<List<String>> phoneListList;
```

<br/>

## ☑️ 쿼리 메서드 컨밴션

> ### `쿼리 실행 순서`에 따라 메서드 이름을 구성해주세요

```java
// postgerSQL 의 주요 쿼리 실행 순서
// 주로 사용하는 쿼리에 대해서만 명시하였습니다.
(from) -> join -> where -> (select) -> order by -> limit / offset
```

> ### 일반적인 상황에서는 `JPA 기본 쿼리 메서드`를 사용하도록 합니다.
<br/>

> ### 메인 조건 - deletedAtIsNull - orderBy 순서로 작성합니다.

```java
// 특정 이메일을 가진 활성 상태의 사용자들을 ID 역순으로 정렬
Optional<UserEntity> findByEmailAndDeletedAtIsNullOrderByIdDesc(String email);
```
<br/>

> ### `Fetch Join`이 필요한 경우 `JPQL` 을 사용합니다. (선택)

```java
find[찾고자 하는 요소]FetchJoin[속성명]By[조건]DeletedAtIsNullOrderBy[정렬기준].

@Query( "select o from OrderEntity o " +
        "where o.id = :orderId " +
        "and o.deletedAt is null " +
        "order by o.createdAt desc")
List<OrderEntity> findOrderListFetchJoinUserByIdAndDeletedAtIsNullOrderByCreatedAtDesc(@Param("orderId") Long orderId);
```
<br/>

> ### `동적 쿼리`가 필요한 경우 `QueryDSL` 을 사용합니다.

```java
find[찾고자 하는 요소]By[조건]AndDeletedAtIsNullWithConditions

public List<OrderEntity> findOrderListByUserIdAndDeletedAtIsNullWithConditions(Long userId, String status, String sort)
```
<br/>

> ### 동적쿼리 작성 간 **BooleanExpression** 을 사용하여 표현합니다.

```java
private BooleanExpression usernameLike(String username) {
        return !hasText(username) ? null : order.user.username.containsIgnoreCase(username);
    }
```
<br/>

> ### `BooleanExpression` 메서드에 `Eq, Like` 접미사를 붙입니다.

```java
// Eq : equal 연산자에 해당하는 메서드
private BooleanExpression statusEq(String status)
private BooleanExpression typeEq(String type)

// Like : like 연산자에 해당하는 메서드
private BooleanExpression usernameLike(String username)
private BooleanExpression storeNameLike(String storeName)
```
<br/>

> ### `OrderSpecifier<?>` 를 이용하여 동적 정렬을 구현합니다.

```java
private OrderSpecifier<?> orderSpecifier(String sort) {

        SortType sortType = SortType.fromString(sort);

        return switch (sortType) {
            case OLDEST -> order.createdAt.asc();
            case PRICE_HIGH -> new OrderSpecifier<>(
                    com.querydsl.core.types.Order.DESC,
                    getOrderPriceSumByOrderIdQuery()
            );
            case PRICE_LOW -> new OrderSpecifier<>(
                    com.querydsl.core.types.Order.ASC,
                    getOrderPriceSumByOrderIdQuery()
            );
            default -> order.createdAt.desc();
        };
    }
```

<br/>

---

### 참고 : [코딩컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION)