## JPA(Java Persistence Api)
- Java 객체와 DB 테이블 자동으로 그대로 매핑하여 처리 → SQL까지 자동으로 생성
- ORM : 객체와 DB의 데이터를 자동으로 매핑 시켜주는 프레임워크

- 장점
    - 객체지향 관점에서 개발할 수 있게 하고, 개발을 용이하게 해주어서 DB와 Java 간의 불일치 해소
    - DBMS에 독립적 → DB가 변경되어도 수정 불필요
    - Java에서의 ORM을 위한 표준화된 인터페이스 제공 → 특정 제품에 종속 X, 개발자 간에 협의 용이, 일관된 방식으로 개발 가능
    - JPA는 SQL 문을 만들 필요가 없어 → 자동화되고 반복작업을 줄여줌
    
- 단점
    - SQL 문을 사용하는 것이 아니라 새롭게 배워야 해서 → MyBatis에 비해 배우기 어려움
    - 복잡한 쿼리를 만드는데 용이 X
    - 성능에 대한 고려 필요 → N+1 문제, 불필요한 쿼리 발생 가능 …

## MyBatis
- MyBatis 내부에 Boilerplate 코드가 구현되어 있어서 → Java 메소드 선언과 SQL 문만 작성하면 MyBatis가 자동으로 매핑
    - * Boilerplate 코드 : 모든 코드를 작성하기 위해 항상 필요한 부분
- SQL Mapper : 개발자가 작성한 SQL 실행 결과를 객체에 매핑 시켜주는 프레임워크

- 장점
    - SQL 문을 별도로 Java 코드와 분리하여 → SQL 개발과 유지 보수에 용이
    - 동적인 SQL(Dynamic SQL) 생성 기능 제공
        - 프로그램 실행 중에 입력되는 파라미터에 따라 서로 다른 SQL 문을 동적으로 생성
            
            ```sql
            SELECT * FROM 테이블명 WHERE 컬럼명 = "파라미터";
            
            SELECT * FROM 테이블명 WHERE 컬럼명 = #{파라미터};
            ```
            
        - `<if>`, `<choose>` 태그 등
    - SQL 직접 제어하여 → 복잡하거나 최적화된 쿼리 작성에 적합
    - SQL 을 이미 알고 있는 경우 별도의 학습이 크게 필요하지 않음
    
- 단점
    - CRUD 와 같은 단순 작업에 반복
    - DB에 종속적 → DB를 변경하려면 SQL문 전체 수정 필요

## QueryDSL
- JPQL을 자바 코드로 안전하게 생성하고 동적 조건 조립이 가능한 타입 세이프 DSL 프레임워크
- 정적 타입을 이용하여 SQL과 같은 쿼리 생성
- JPA의 복잡한 쿼리, 동적 쿼리 문제를 해결할 수 있음

- 장점
    - 문자가 아닌 코드로 쿼리를 작성하여 → 컴파일 시점에 문법 오류 확인 가능
    - 복잡한 쿼리나 동적 쿼리 작성 편리
    - 메서드 체이닝으로 쿼리 구조 직관적 포현 → 가독성 좋음

- 단점
    - 초기 설정 복합 → Q클래스 생성 필요
    - JPA를 모르면 사용 어려움

## 비교
  | JPA | MyBatis | QueryDSL
-- | -- | -- | --
장점 | DBMS에 독집적 | 쉬운 학습, 동적 SQL | 가독성, 타입 안정, 컴파일 시점 오류 확인
단점 | 성능 이슈, 학습 필요 | DB 종속, 반복 작업 | 초기 설정 복잡, JPA 필요
개발 방식 | 객체 지향 매핑 | SQL 중심 | JPA 기반 정적 타입 쿼리 생성
쿼리 작성 방식 | 자동 생성(JPQL) | 수동작성(SQL) | 자바 DSL 방식
복잡한 쿼리 | 어려움 | 유리 | 유리
학습 곡선 | 높음 | 낮음 | JPA 선행 필요


## 선택 가이드
단순 CRUD | JPA
-- | --
조건, 필터 중심 검색 | QueryDSL
통계/분석 및 대량 처리 | MyBatis
트랜잭션 안에서 여러 테이블 동시에 업데이트 필요 | JPA
복잡한 쿼리 | QueryDSL or MyBatis


## ✅ 결정 → JPA + QueryDSL
- 간단하고 빠른 CRUD 구현 → JPA
- 주문 내역을 바탕으로 재고 관리를 해야 하는 등 복잡한 쿼리가 필요 → QueryDSL
- 객체지향적인 설계와 유지보수
- 쉬운 트랜잭션 연동

## 참고
- https://www.elancer.co.kr/blog/detail/231
- https://m.blog.naver.com/PostView.nhn?blogId=admass&logNo=220870636605&proxyReferer=https:%2F%2Fwww.google.com%2F
- https://mozzi-devlog.tistory.com/65
- https://okky.kr/articles/1482198