<h1> TaskScheduler로 운영 상태 자동 변경 </h1>

### **설명**

- **TaskScheduler**를 사용하여 식당의 운영 시간(OPEN/CLOSED)을 기준으로 **미리 예약된 작업을 실행**해 운영 상태를 자동으로 업데이트.

### **장점**

1. **미리 계산된 상태 정보 제공**
    - 운영 상태가 미리 업데이트되어 저장되므로, **조회 시 추가 계산 없이 빠르게 반환** 가능.
    - 대량의 요청이 몰릴 경우에도 조회 성능을 보장.
2. **복잡한 이벤트 트리거 가능**
    - **TaskScheduler**를 활용하여 **상태 변화 기반의 다양한 이벤트**를 유연하게 구현 가능.
    - 예: 마감 직전 알림, 특정 시간대 할인 적용 등.
3. **데이터 동기화 문제 감소**
    - **상태 변경 작업이 중앙화**되어, 데이터 일관성과 동기화 문제를 줄임.
4. **확장 가능한 비즈니스 로직**
    - TaskScheduler를 활용해 **식당 상태와 관련된 새로운 요구사항**(예: 자동 알림, 예약 시스템 연계 등)을 추가 구현하기 쉬움.

<details>
<summary>**코드 스니펫: TaskScheduler로 구현된 주요 로직**</summary>

```java
@Component
@RequiredArgsConstructor
public class OperationStatusSchedulerImpl implements OperationStatusScheduler {

    private final TaskScheduler taskScheduler; // Spring TaskScheduler 사용
    private final TransactionTemplate transactionTemplate; // 트랜잭션 관리
    private final RestaurantRepository restaurantRepository;

    // 스케줄 작업을 저장하기 위한 Map
    private final Map<Long, List<ScheduledFuture<?>>> scheduledTasks = new ConcurrentHashMap<>();

    @Override
    public void scheduleOperationStatusChange(RestaurantEntity restaurant) {
        // 1. 기존 예약 작업 취소
        cancelScheduledTasks(restaurant.getId());

        // 2. 새로운 예약 작업 생성
        List<ScheduledFuture<?>> tasks = new ArrayList<>();
        restaurant.getOperatingHourEntityList().forEach(hour -> {
            // OPEN 상태로 변경 예약
            LocalDateTime openTime = calculateNextExecutionTime(hour.getOperationDayOfWeek(), hour.getOpenAt());
            ScheduledFuture<?> openTask = taskScheduler.schedule(() -> {
                executeInTransaction(restaurant, OperationStatus.OPEN); // OPEN 상태로 변경
            }, openTime.atZone(ZoneId.systemDefault()).toInstant());
            tasks.add(openTask);

            // CLOSED 상태로 변경 예약
            LocalDateTime closeTime = calculateNextExecutionTime(hour.getOperationDayOfWeek(), hour.getClosedAt());
            ScheduledFuture<?> closeTask = taskScheduler.schedule(() -> {
                executeInTransaction(restaurant, OperationStatus.CLOSED); // CLOSED 상태로 변경
            }, closeTime.atZone(ZoneId.systemDefault()).toInstant());
            tasks.add(closeTask);
        });

        // 3. 예약된 작업 저장
        scheduledTasks.put(restaurant.getId(), tasks);
    }

    // 기존 예약 작업 취소
    private void cancelScheduledTasks(Long restaurantId) {
        List<ScheduledFuture<?>> tasks = scheduledTasks.remove(restaurantId);
        if (tasks != null) {
            tasks.forEach(task -> task.cancel(false));
        }
    }

    // 다음 실행 시간을 계산
    private LocalDateTime calculateNextExecutionTime(String operationDayOfWeek, LocalTime targetTime) {
        LocalDateTime now = LocalDateTime.now(); // 현재 시간
        java.time.DayOfWeek currentDay = now.getDayOfWeek();
        OperationDayOfWeek customDay = OperationDayOfWeek.fromString(operationDayOfWeek);
        java.time.DayOfWeek targetDay = java.time.DayOfWeek.valueOf(customDay.name());

        int daysUntilTarget = targetDay.getValue() - currentDay.getValue();
        if (daysUntilTarget < 0) {
            daysUntilTarget += 7; // 음수일 경우 다음 주로 이동
        }

        return now.plusDays(daysUntilTarget)
                .withHour(targetTime.getHour())
                .withMinute(targetTime.getMinute())
                .withSecond(0);
    }

    // 트랜잭션 내 상태 변경 실행
    private void executeInTransaction(RestaurantEntity restaurant, OperationStatus newStatus) {
        transactionTemplate.execute(status -> {
            restaurant.updateOperationStatus(newStatus); // 상태 변경
            restaurantRepository.save(restaurant); // 변경된 상태 저장
            return null; // 트랜잭션 종료
        });
    }
}
```

</details>

---

### **조회 시 운영 상태 계산**

### **설명**

- 운영 상태를 미리 계산하지 않고, 조회 요청 시 **현재 시간과 운영 시간을 비교**하여 실시간으로 상태를 계산하는 방식.

### **장점**

1. **확장성**
    - 스케줄링 작업이 없으므로, **식당 수가 증가해도 서버 리소스 부담이 적음.**
2. **운영 시간 변경 즉시 반영**
    - 운영 시간이 변경되면 스케줄을 새로 등록할 필요 없이 **실시간 데이터 조회로 즉시 반영** 가능.
3. **스케줄 관리 부담 감소**
    - 별도의 예약 작업이 없어 스케줄 관리와 관련된 복잡성이 감소.

<details>
<summary>**코드스니펫: 조회 시 상태 계산 방식**</summary>

```java
public OperationStatus determineOperationStatus(RestaurantEntity restaurant) {
    // 현재 시간과 운영 시간을 비교하여 상태 계산
    LocalDateTime now = LocalDateTime.now();
    return restaurant.getOperatingHourEntityList().stream()
        .anyMatch(hour -> isWithinOperatingHours(hour, now))
        ? OperationStatus.OPEN : OperationStatus.CLOSED;
}

private boolean isWithinOperatingHours(OperatingHourEntity hour, LocalDateTime now) {
    // 현재 요일과 시간으로 운영 상태를 계산
    return now.getDayOfWeek().toString().equals(hour.getOperationDayOfWeek())
        && !now.toLocalTime().isBefore(hour.getOpenAt())
        && !now.toLocalTime().isAfter(hour.getClosedAt());
}
```

</details>

---

### **제약 사항 비교**

- **TaskScheduler 방식**
    - **확장성 문제**
        - TaskScheduler로 관리해야 하는 작업 수가 많아지면 **성능 저하 및 서버 과부하** 발생 가능.
    - **스케줄 관리의 복잡성**
        - 운영 시간 변경 시 기존 스케줄을 취소하고 새로 등록해야 함.
        - 반복적인 작업 등록/취소 과정에서 관리 비용 증가.
- **조회 시 상태 계산 방식**
    - **조회 성능 부담**
        - **매 조회 시 운영 시간을 계산**하므로, 대량의 조회 요청에서는 서버 부하가 증가.
        - 특히, 운영 시간이 복잡하거나 요일별로 다를 경우, 계산 로직이 추가되면서 성능 저하.
    - **상태 기반 이벤트 처리 어려움**
        - TaskScheduler와 달리, **조회 시점 외에 상태 변화에 따른 이벤트 트리거 구현이 어려움.**
        - 예: 마감 10분 전 알림 같은 작업은 구현 복잡성이 증가.

---

### **TaskScheduler를 선택한 이유**

1. **조회 성능 우선**
    - 미리 상태를 계산하고 저장하여, **조회 시 추가 연산 없이 빠르게 상태 데이터를 제공**.
    - 대규모 트래픽에서도 안정적인 성능을 보장.
2. **상태 변화 기반의 이벤트 처리**
    - TaskScheduler는 **상태 변화에 따라 알림, 쿠폰 발급 등 연쇄적인 비즈니스 로직**을 유연하게 구현 가능.
3. **데이터 일관성 확보**
    - 상태 변경 작업이 중앙화되어 데이터 동기화 문제를 줄임.
    - 항상 정확하고 일관된 상태 정보를 제공.

---

참고자료
- https://xxeol.tistory.com/53
- https://velog.io/@gnstjdqkr/Spring-Boot-%EC%98%88%EC%95%BD-%EC%95%8C%EB%A6%BC%EC%9D%84-%EC%9C%84%ED%95%9C-%EB%8F%99%EC%A0%81-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81with.-TaskScheduler
- https://devsungwon.tistory.com/entry/Spring-TaskScheduler%EB%A1%9C-%EB%8F%99%EC%A0%81-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0-%EA%B3%A0%EC%A0%95%EB%90%98%EC%A7%80-%EC%95%8A%EC%9D%80-%EC%8B%9C%EA%B0%84
- https://devel-repository.tistory.com/47#google_vignette