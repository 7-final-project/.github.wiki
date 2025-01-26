### MySQL과 PostgreSQL의 장단점

**MySQL의 장점:**

- **단순성과 사용 용이성:**
    
    MySQL은 설치 및 설정이 비교적 간단하며, 사용자 친화적인 인터페이스를 제공합니다.
    
- **빠른 읽기 성능:**
    
    읽기 작업에서 우수한 성능을 보이며, 특히 읽기 위주의 애플리케이션에 적합합니다.
    

**MySQL의 단점:**

- **제한된 기능 지원:**
    
    고급 기능(예: 복잡한 쿼리, 저장 프로시저, 트리거 등)의 지원이 PostgreSQL에 비해 부족할 수 있습니다.
    
- **ACID 준수의 한계:**
    
    InnoDB 스토리지 엔진을 사용하지 않을 경우, 트랜잭션의 일관성과 신뢰성이 떨어질 수 있습니다.
    
    *(ACID: 데이터의 일관성과 신뢰성을 보장하는 트랜잭션 속성)*
    
    *(InnoDB: MySQL에서 ACID를 지원하는 스토리지 엔진)*
    

---

**PostgreSQL의 장점:**

- **풍부한 기능 지원:**
    
    복잡한 쿼리, 저장 프로시저, 트리거, 사용자 정의 함수 등 다양한 고급 기능을 제공합니다.
    
- **엄격한 ACID 준수:**
    
    모든 트랜잭션에서 원자성, 일관성, 고립성, 지속성을 보장하여 데이터 무결성을 유지합니다.
    
- **확장성 및 확장 가능한 아키텍처:**
    
    대규모 데이터 처리와 복잡한 작업에 적합하며, 파티셔닝과 샤딩을 통한 확장이 가능합니다.
    
    *(파티셔닝: 데이터를 여러 부분으로 나눠서 저장)*
    
    *(샤딩: 데이터를 여러 서버로 분산해 저장)*
    

**PostgreSQL의 단점:**

- **설정 및 관리의 복잡성:**
    
    다양한 기능과 설정 옵션으로 인해 초기 설정과 관리가 복잡할 수 있습니다.
    
- **쓰기 성능:**
    
    쓰기 작업에서의 성능이 MySQL에 비해 낮을 수 있습니다.

---

### MSA와 대규모 트래픽 환경에서 PostgreSQL을 선택한 이유

**MySQL:**

MySQL은 단순성과 빠른 읽기 성능에서 강점이 있습니다. 특히 읽기 위주의 애플리케이션이나 단순한 트랜잭션 환경에서는 MySQL이 적합합니다. 그러나 고급 쿼리 처리, 복잡한 데이터 모델링, 또는 대규모 데이터 처리에 있어 확장성과 기능적인 제약이 존재합니다. 또한, InnoDB와 같은 스토리지 엔진을 통해서만 ACID를 보장합니다.

**PostgreSQL:**

PostgreSQL은 MySQL보다 고급 기능과 확장성을 지원하며, 복잡한 데이터 처리와 대규모 트랜잭션에 더 적합합니다.

- 엄격한 ACID 준수와 고급 기능(예: JSONB, 배열 데이터 타입, 복잡한 쿼리 최적화)을 제공하여 데이터의 일관성을 유지합니다.
- 대규모 트래픽 환경에서 데이터를 파티셔닝하거나 샤딩하여 확장할 수 있어 MSA와 같은 분산 환경에 적합합니다.
- 복잡한 비즈니스 로직이 요구되는 서비스에서도 PostgreSQL의 기능들은 일부 NoSQL도 지원하고 최다 SQL표준을 지원하기에 MySQL보다 유연하게 대응할 수 있습니다.따라서 MSA와 대규모 트래픽 환경에서는 PostgreSQL의 확장성과 데이터 처리 능력이 더 우수하여 선택되었습니다.

---

참고 자료
- [[PostgreSQL 공식 문서](https://www.postgresql.org/docs/)](https://www.postgresql.org/docs/)
- https://bitnine.tistory.com/516
- https://itibiza.tistory.com/entry/%EA%B0%80%EC%9E%A5-%ED%95%AB%ED%95%9C-DB-postgresql-%EA%B0%9C%EB%85%90%EA%B3%BC-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0
- https://ysyblog.tistory.com/390#google_vignette
- https://www.integrate.io/ko/blog/postgresql-vs-mysql-which-one-is-better-for-your-use-case-ko/
- https://f-lab.kr/insight/mysql-vs-postgresql
- https://www.elancer.co.kr/blog/detail/737
- https://bommbom.tistory.com/entry/PostgreSQL-vs-MySQL-%EC%98%A4%ED%94%88%EC%86%8C%EC%8A%A4-db-%EB%AD%90%EA%B0%80-%EB%8D%94-%EC%A2%8B%EC%9D%84%EA%B9%8C#google_vignette