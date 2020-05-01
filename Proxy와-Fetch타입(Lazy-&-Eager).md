# Proxy에 대해서
## Proxy에 대한 기본 이해
- entityManager.getReference() 조회할 경우, Proxy 객체로 조회가 된다.
  - 즉, 바로 DB에 조회되지 않고, 사용할 때 DB에 조회된다.
- Class: HibernateProxyClass
- 하이버네이트가 내부적으로 실제 Entity 클래스를 상속받은 객체로 구현한다.
  - 내부적으로 Proxy안에는 엔티티와 연결할 target 객체를 가지고 있다.

## Proxy 특징
- entityManager.find(), entityManager.getReference할 때나 사용하는 클래스는 Entity클래스지만 실제로는 Proxy 객체일 수도 있고 Entity 객체일 수 있다는 것.
- 따라서 타입 비교할 경우, ==를 사용하지 말고, instanceOf를 사용하여 타입 체크를 하도록 한다.

## Proxy 심화
- 같은 트랜잭션 내에서 find를 통해 값을 조회 하여 영속성 컨텍스트(1차 캐시)에 들어 있는 경우, 이후 getReference를 해도 Proxy객체가 아닌 find를 통해 조회한 엔티티 객체를 반환한다.
- 반대로 먼저, 같은 트랜잭션 내에서 getReference를 통해 Proxy객체를 조회한 경우, 동일한 값에 대해 find해도 Proxy 객체가 반환된다.
- 이와 같은 결과가 나오는 이유는 하이버네이트 내에서 동일한 값에 대해서 "동일성 보장(==)"을 지원해야하기 때문이다.

## Proxy 관련 유틸 메소드
- EntityManagerFactory.getPersistenceUnitUtil.isLoaded(entity): 프록시 객체가 Target(Entity)을 로드 했는지 여부를 확인한다.
- Hibernate.initialize(entity):Proxy객체에 대해서 Target(Entity)를 강제로 가져오도록 한다. (호출되는 즉시 DB에서 가져오게함.)


# FetType 
## Lazy & Eager
- 실무에서는 모든 Entity 매핑을 Lazy로 지정하는 것을 추천한다.
- Lazy로 지정할 경우, 연관관계 객체는 Proxy객체로 가져오게 된다.

## Eager로 사용했을 때의 문제점
- 과도한 join쿼리로 인해 성능 이슈가 발생할 수 있다.
- 즉시로딩(Eager)으로 지정할 경우, 예상치 못한 쿼리가 나갈 수 있다. N+1쿼리
  - ex) Team(One) to User(Many)로 객체 연관관계가 있는 경우. 
  - User에서 ManyToOne을 Eager로 지정했다고 가정하자. 이때 실수로 JPQL을 select u from User u로 쿼리를 조회할 경우
  - Side Effect로 N+1 쿼리가 연쇄적으로 발생한다.
    - User에서 Team을 Eager로 지정해놨기 때문에 select t from Team where TEAM_ID=?가 발생한다.
- 즉, 연관관계는 기본으로 Lazy로 지정해두고 필요한 경우에만 JPQL을 통해 join fetch를 사용하도록 한다.


