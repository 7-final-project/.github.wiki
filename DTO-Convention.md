> ### DTO 네이밍 컨벤션

```java
// DTO 네이밍 컨벤션 정리

// 요청 DTO (Request DTO)
행위 중심: Action + Domain + Suffix
public class GetOrderReqDTO {}           // 특정 주문 정보를 가져오는 요청 DTO
public class SearchOrderReqDTO {}        // 주문 목록 검색 요청 DTO
public class CreateOrderReqDTO {}        // 새로운 주문 생성을 위한 요청 DTO
public class UpdateOrderReqDTO {}        // 주문 정보를 수정하는 요청 DTO
public class DeleteOrderReqDTO {}        // 특정 주문을 삭제하는 요청 DTO
public class GetProductReqDTO {}         // 특정 상품 정보를 가져오는 요청 DTO
public class SearchUserReqDTO {}         // 사용자 목록 검색 요청 DTO
public class GetOrderByIdReqDTO {}       // 주문 ID로 조회 요청 DTO
public class GetOrderByUserIdReqDTO {}   // 사용자 ID로 주문 조회 요청 DTO

// 응답 DTO (Response DTO)
결과 중심: Domain + Action + Suffix
public class OrderGetResDTO {}           // 특정 주문 정보를 반환하는 응답 DTO
public class OrderSearchResDTO {}        // 검색된 주문 목록을 반환하는 응답 DTO
public class OrderCreateResDTO {}        // 생성된 주문 정보를 반환하는 응답 DTO
public class OrderUpdateResDTO {}        // 수정된 주문 정보를 반환하는 응답 DTO
public class OrderDeleteResDTO {}        // 삭제 작업의 결과를 반환하는 응답 DTO
public class ProductGetResDTO {}         // 특정 상품 정보를 반환하는 응답 DTO
public class UserSearchResDTO {}         // 검색된 사용자 목록을 반환하는 응답 DTO
public class OrderGetByIdResDTO {}       // 주문 ID로 조회된 주문 정보를 반환하는 응답 DTO
public class OrderGetByUserIdResDTO {}   // 사용자 ID로 조회된 주문 정보를 반환하는 응답 DTO

// 역할이 존재하는 경우
권한 + Action + Domain + Suffix
public class AdminGetOrderReqDTO {}      // 관리자가 주문 정보를 조회하는 요청 DTO
public class AdminSearchUserReqDTO {}    // 관리자가 사용자 정보를 검색하는 요청 DTO
public class ManagerUpdateProductReqDTO {} // 관리자가 상품 정보를 수정하는 요청 DTO
public class CustomerOrderGetResDTO {}   // 고객에게 반환되는 주문 정보 응답 DTO
public class AdminOrderSearchResDTO {}   // 관리자에게 반환되는 주문 검색 결과 응답 DTO
```
<br/>

> ###  ResDTO 예시

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ResDTO<T> {
    private Integer code;
    private String message;
    private T data;
}
```
<br/>

> ### 컨트롤러에서 DTO 리턴 예시

</aside>

```java
return new ResponseEntity<>(
                ResDTO.<ResOrderGetByIdDTO>builder()
                        .code(HttpStatus.OK.value())
                        .message("주문 조회에 성공했습니다.")
                        .data(ResOrderGetByIdDTO.of(orderEntity))
                        .build(),
                HttpStatus.OK
        );
```
<br/>

> ### 컨트롤러에서 PUT / DELETE 리턴 예시
> put 과 delete 는 `response dto` 를 생성하지 않습니다.

```java
return new ResponseEntity<>(
                ResDTO.builder()
                        .code(HttpStatus.OK.value())
                        .message("주문 수정에 성공하였습니다.")
                        .build(),
                HttpStatus.OK
        );
```
<br/>

---

> ### ResponseDTO 예시
> `static inner class` 를 만들어서 `여러 DTO에서 같은 inner 클래스명`을 재사용합니다.

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ResOrderGetByIdDTO {

    private Order order;
  
    public static ResOrderGetByIdDTO of(OrderEntity orderEntity) {
        return ResOrderGetByIdDTO.builder()
                .order(OrderDTO.from(orderEntity))
                .build();
    }

    @Getter
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    public static class Order {
    
        private Long orderId;
        private String status;
        private LocalDateTime createdAt;
        private List<OrderLine> orderLineList;

        private static Order from(OrderEntity orderEntity) {
            return Order.builder()
                    .orderId(orderEntity.getId())
                    .status(orderEntity.getStatusType().getStatus())
                    .createdAt(orderEntity.getCreatedAt())
                    .orderLineList(OrderLine.from(orderEntity.getOrderLineEntityList()))
                    .build();
        }

        @Getter
        @Builder
        @NoArgsConstructor
        @AllArgsConstructor
        public static class OrderLine {

            private Long productId;
            private int count;
            private int supplyPrice;

            private static List<OrderLine> from(List<OrderLineEntity> orderLineEntityList) {
                return orderLineEntityList.stream()
                        .map(OrderLine::from)
                        .toList();
            }

            private static OrderLine from(OrderLineEntity orderLineEntity) {
                return Order.OrderLine.builder()
                        .productId(orderLineEntity.getProductId())
                        .count(orderLineEntity.getCount())
                        .supplyPrice(orderLineEntity.getSupplyPrice())
                        .build();
            }
        }
    }
}
```
<br/>

---

> ### List DTO 예시
> 변수가 리스트 하나라면 클래스명은 `Table` 로 작성합니다.

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ResOrderTableDTO {

    private List<Order> orderList;

    public static List<ResOrderGetByIdDTO> of(List<OrderEntity> orderEntityList) {
        return orderEntityList.stream()
                .map(orderEntity -> ResOrderGetByIdDTO.builder()
                        .orderList(List.of(Order.from(orderEntity))) // 각 엔티티에서 Order를 List로 래핑
                        .build())
                .toList();
    }

    @Getter
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    private static class Order {

        private Long orderId;
        private String status;
        private LocalDateTime createdAt;
        private List<OrderLine> orderLineList;

        private static Order from(OrderEntity orderEntity) {
            return Order.builder()
                    .orderId(orderEntity.getId())
                    .status(orderEntity.getStatusType().getStatus())
                    .createdAt(orderEntity.getCreatedAt())
                    .orderLineList(OrderLine.from(orderEntity.getOrderLineEntityList()))
                    .build();
        }

        @Getter
        @Builder
        @NoArgsConstructor
        @AllArgsConstructor
        private static class OrderLine {

            private Long productId;
            private int count;
            private int supplyPrice;

            private static List<OrderLine> from(List<OrderLineEntity> orderLineEntityList) {
                return orderLineEntityList.stream()
                        .map(OrderLine::from)
                        .toList();
            }

            private static OrderLine from(OrderLineEntity orderLineEntity) {
                return OrderLine.builder()
                        .productId(orderLineEntity.getProductId())
                        .count(orderLineEntity.getCount())
                        .supplyPrice(orderLineEntity.getSupplyPrice())
                        .build();
            }
        }
    }
}
```
<br/>

---

> ### Page DTO 예시
> `PageModel을 상속`하여 구성합니다.
> PageImpl을 상속할 경우 `불필요한 pagination 정보들이 출력`되기 때문입니다.

```java
@Getter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ResOrderGetByUserIdDTO {

    private OrderPage orderPage;

    public static ResOrderGetByUserIdDTO of(Page<OrderEntity> orderPage,  Map<Long, List<OrderLineEntity>> orderLineEntityListMap) {
        return ResOrderGetByUserIdDTO.builder()
                .orderPage(new OrderPage(orderPage, orderLineEntityListMap))
                .build();
    }

    public static class OrderPage extends PagedModel<OrderPage.Order> {

        private OrderPage(Page<OrderEntity> orderPage, Map<Long, List<OrderLineEntity>> orderLineEntityListMap) {
            super(
                    new PageImpl<>(
                            Order.from(orderPage.getContent(), orderLineEntityListMap),
                            orderPage.getPageable(),
                            orderPage.getTotalElements()
                    )
            );
        }

        @Getter
        @Builder
        @NoArgsConstructor
        @AllArgsConstructor
        private static class Order {

            private Long orderId;
            private String status;
            private LocalDateTime createdAt;
            private List<OrderLine> orderLineList;

            private static List<Order> from(List<OrderEntity> orderEntities,  Map<Long, List<OrderLineEntity>> orderLineEntityListMap) {
                return orderEntities.stream()
                        .map(orderEntity -> from(orderEntity, orderLineEntityListMap))
                        .toList();
            }

            private static Order from(OrderEntity orderEntity, Map<Long, List<OrderLineEntity>> orderLineEntityListMap) {
                return Order.builder()
                        .orderId(orderEntity.getId())
                        .status(orderEntity.getStatusType().getStatus())
                        .createdAt(orderEntity.getCreatedAt())
                        .orderLineList(OrderLine.from(orderLineEntityListMap.get(orderEntity.getId())))
                        .build();
            }

            @Getter
            @Builder
            @NoArgsConstructor
            @AllArgsConstructor
            private static class OrderLine {

                private Long productId;
                private int count;
                private int supplyPrice;

                private static List<OrderLine> from(List<OrderLineEntity> orderLineEntityList) {
                    return orderLineEntityList.stream()
                            .map(OrderLine::from)
                            .toList();
                }

                private static OrderLine from(OrderLineEntity orderLineEntity) {
                    return OrderLine.builder()
                            .productId(orderLineEntity.getProductId())
                            .count(orderLineEntity.getCount())
                            .supplyPrice(orderLineEntity.getSupplyPrice())
                            .build();
                }
            }
        }
    }
}
```
<br/>

> ### Response DTO 리턴 예시

```java
@Transactional(readOnly = true)
public ResponseEntity<ResDTO<ResProductGetDTO>> getBy(Pageable pageable) {

     Page<ProductEntity> productEntityPage = productRepository.findByDeletedAtIsNull(pageable);

      return new ResponseEntity<>(
             ResDTO.<ResProductGetDTO>builder()
                    .code(HttpStatus.OK.value())
                    .message("상품 조회에 성공했습니다.")
                    .data(ResProductGetDTO.of(productEntityPage))
                    .build(),
              HttpStatus.OK
     );
}
```