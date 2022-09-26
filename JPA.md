JPA 제공 기능

엔티티와 테이블 매핑하는 설계부분
매핑한 엔티티를 사용하는 부분
1. EntityManagerFactory & EntityManager
엔티티 매니저 팩토리는 엔티티 매니저를 만드는 공장으로, 생산 비용이 매우 크기에 하나의 팩토리가 어플리케이션 전체에서 공유되도록 설계되어 있다. thread-safe
엔티티 매니저는 엔티티를 수정, 삭제, 저장, 조회하는 등 엔티티와 관련된 일을 처리한다.  non-thread-safe

![20210505_142615-768x491](https://user-images.githubusercontent.com/40025875/192181633-b0a80799-e60b-414c-8d87-40272e17cddd.png)

EMF는 다수의 EM을 보유하고 EM은 필요 시 커넥션을 획득한다. JPA 구현체는 EMF 생성 시 커넥션풀을 생성한다.

2. 영속성 컨텍스트(persistence context)
> 엔티티를 영구 저장하는 환경
`em.persist(member);`
persist 메소드는 엔티티 매니저를 사용해서 회원 엔티티를 영속성 컨텍스트에 저장한다.

3. 엔티티 생명주기
비영속(new/transient) : 영속성 컨텍스트와 전혀 관련없는 상태
영속(managed) : 영속성 컨텍스트에 저장된 상태
준영속(detached) : 영속성 컨텍스트에 저장되었다가 분리된 상태
삭제(removed) : 삭제된 상태

![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192181721-001c62f2-60cc-4a3d-acb1-ec3ec55682bc.png)

비영속 – 객체를 생성한 상태
`Member member = new Member(); 
member.setId("member1");
member.setUsername("회원1");`

영속 – 엔티티 매니저를 통해서 엔티티를 영속성 컨텍스트에 저장한 상태
`em.persist(member);
em.find(member);`

준영속 – 영속 상태의 엔티티를 영속성 컨텍스트가 관리하지 않는 상태
`em.detach() : 엔티티를 준영속 상태로 만듬
em.close() : 영속성 컨텍스트 닫음
em.clear() : 양속성 컨텍스트 초기화`

삭제 – 엔티티를 영속성 컨텍스트와 DB에서 삭제한 상태
`em.remove(member);`

4. 영속성 컨텍스트의 특징영속성 컨텍스트와 식별자 값 - 영속성 컨텍스트는 엔티티를 식별자 값(@Id)로 구분한다. 따라서 영속상태는 식별자 값이 반드시 있어야 한다.영속성 컨텍스트와 데이터베이스 저장 - JPA는 보통 트랜잭션을 커밋하는 순간 영속성 컨텍스트에 새로 저장된 엔티티를 데이터베이스에 반영한다. 이것을 플러시(flush)라고 한다.영속성 컨텍스트가 엔티티 관리할때 장점- 1차 캐시- 동일성 보장- 트랜잭을 지원하는 쓰기 지연- 변경 감지- 지연 로딩4.1. 엔티티 조회영속성 컨텍스트는 내부에 캐시를 가지고 있는데 이를 1차 캐시라 한다.// 엔티티 생성(비영속) 
Memeber member = new Member(); 
member.setId("member1"); 
member.setUsername("깡냉"); 

// 1차 캐시 저장 
em.persist(member);

// 1차 캐시 조회
Member findMember = em.find(Member.class, "member1");
![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182058-7933f50e-a2f6-468f-9a89-393a0dc3efb7.png)

4.1.1 1차 캐시에서 조회
`Member member = em.find(Member.class, "member1");`
em.find() 호출시 , 엔티티가 1차 캐시에 존재하지 않는다면 엔티티 매니저는 데이터베이스를 조회해서 엔티티를 생성한다. 그리고 1차 캐시에 저장한 후에 영속 상태의 엔티티를 반환하게된다.
![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182259-0bbbe077-c3e6-4467-ac65-858a06af12e4.png)

4.1.2 데이터베이스에서 조회

em.find() 호출시 , 엔티티가 1차 캐시에 존재하지 않는다면 엔티티 매니저는 데이터베이스를 조회해서 엔티티를 생성한다. 그리고 1차 캐시에 저장한 후에 영속 상태의 엔티티를 반환하게된다.

`Member member2 = em.find(Member.class, "member2");`
![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182290-277c9870-4e22-4806-8dd3-44d51e917905.png)

4.2 엔티티 등록
`EntityManager em = emf.createEntityManager();
EntityTransaction transaction = em.getTransaction();
// 엔티티 매니저는 데이터 변경 시 트랜잭션을 시작해야 한다
transaction.begin(); // [트랜잭션] 시작
 
em.persist(memberA);
em.persist(memberB); 
// 영속 상태이며, DB INSERT SQL을 보내지 않음
 
transaction.commit(); // [트랜잭션] 커밋`
엔티티 매니저는 트랜잭션을 커밋하기 전까지 내부 쿼리 저장소에 sql을 모아둔다. 그리고 트랜잭션 커밋 시점에 모아둔 쿼리를 데이터베이스에 보낸다.
이를 트랜잭션을 지원하는 쓰기 지연(transactional write-behind)라고 한다. 이를 잘 활용하면 모아둔 쿼리를 데이터베이스에 한 번에 전달해서 성능을 최적화 할 수 있다.

![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182329-b2cd664c-352c-47c2-bb98-b4712a7e64ab.png)

트랜잭션 커밋 시 엔티티 매니저는 영속성 컨텍스트를 플러시 한다. 플러시는 영속성 컨텍스트의 변경 내용을 데이터베이스에 동기화 하는 작업으로 CRUD 엔티티를 데이터베이스에 반영한다.
![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182348-b5004944-4969-42c7-a47e-9706999b5a5e.png)

4.3 엔티티 수정

SQL 사용 시 수정 쿼리를 직접 작성해야 한다. 요구사항이 변경 하면 해당 쿼리도 수정해야 한다.

JPA는 엔티티 수정 시 엔티티를 조회해서 데이터만 변경하면 커밋 시점에 데이터베이스에 반영된다. 이처럼 엔티티의 변경사항을 데이터베이스에 자동으로 반영하는 기능을 변경 감지(dirty checking)라 한다.

![img1 daumcdn](https://user-images.githubusercontent.com/40025875/192182364-489e7142-7619-401f-ab93-cec290767cbd.png)

PA는 엔티티를 영속성 컨텍스트에 보관할 때, 최초 상태를 복사해서 저장해두는데 이것을 스냅샷이라 한다.

1. 트랜잭션을 커밋하면 엔티티 매니저 내부에서 먼저 플러시(flush())가 호출된다.
2. 엔티티와 스냅샷을 비교해서 변경된 엔티티를 찾는다.
3. 변경된 엔티티가 있으면 수정 쿼리를 생성해서 쓰기 지연 SQL 저장소에 보낸다.
4. 쓰기 지연 저장소의 SQL을 데이터베이스에 보낸다.
5. 데이터베이스 트랜잭션을 커밋한다.

4.4. 엔티티 삭제
`Member memberA = em.find(Member.class, "memberA");
em.remove(memberA);`

em.remove()에 삭제 대상 엔티티를 넘겨주면 엔티티를 삭제한다. 엔티티 등록과 비슷하게 삭제 쿼리를 쓰기 지연 SQL 저장소에 등록한다. 이 후 트랜잭션을 커밋하게되면 플러시가 호출되어 실제 데이터베이스에 삭제 쿼리를 전달하게 된다.
em.remove(memberA)를 호출하는 순간 memberA는 영속성 컨텍스트에서 제거된다.

 

5. 플러시
플러시(flush)는 영속성 컨텍스트의 변경 내용을 데이터베이스에 반영(동기화)한다.  플러시 실행 시 다음 이벤트 발생

컨텍스트의 모든 엔티티를 스냅샷과 비교해 수정된 엔티티를 찾는다. 수정된 엔티티는 쓰기 지연 SQL 저장소에 등록한다.
 쓰기 지연 SQL 저장소의 쿼리를 실행한다.
플러시 사용방법은 아래와 같다.

1. em.flush() 호출 – 거의 사용 않는다.
2. 트랜잭션 커밋 시 호출
3. JPQL 쿼리 실행 시 플러시 자동 호출

`em.persist(memberA);
em.persist(memberB);

query = em.createQuery("select m from Member m", Member.class);
List<Member> members = query.getResultList();`

JPQL 쿼리 실행 전 플러시가 호출되지 않으면 em.persist() 호출 후 JPQL을 실행하면 원하는 memberA, memberB가 조회되지 않는다. 따라서 JPQL 실행 전 플러시가 자동 호출된다.

 

5.1 준영속

영속상태인 엔티티가 영속성 컨텍스트에서 분리된 상태(detached). 따라서 준영속 상태의 엔티티는 영속성 컨텍스트의 기능을 사용할 수 없다.

준영속 상태로 만드는 방법

1. em.detach(entity) : entity만 준영속 상태로전환
`// 비영속 상태 
Member member = new Member(); 
member.setId("corn"); 
member.setUsername("회원A"); 
 
// 영속 상태 
em.persist(member); 
// 영속성 컨텍스트에서 분리(준영속 상태) 
em.detach(member); 
 
transaction.commit(); // 커밋`

위 코드는 1차 캐시에서 스냅샷으로 저장되었다가 detatch()메소드로 1차 캐시에서 제거된다. 이처럼 영속상태였다가 영속성 컨텍스트에서 관리하지 않는 상태를 준영속 상태라 한다.

2. em.clear() : 영속성 컨텍스트 초기화
`// 영속 상태(엔티티 조회) 
Member member = em.find(Member.class, "memberA"); 
em.clear(); // 영속성 컨텍스트 초기화 
 
// 준영속 상태 
member.setUsername("corn2");`

위 코드는 1차 캐시로 영속성 캐시 내용이 조회되었다고 영속성 컨텍스트가 초기화 되었기에 더이상 영속성 컨텍스트가 관리하지 않는 상태인 준영속 상태이다.

 

3. em.close() : 영속성 컨텍스트 종료

영속성 컨텍스트를 종료하면 해당 영속성 컨텍스트가 관리하던 영속 상태의 엔티티가 모두 준영속 상태가 된다.


ps. 개발자가 직접 준영속 상태로 만드는 일은 드물다.

 
정리

하나의 엔티티 팩토리가 여러개의 엔티티 매니저를 생성한다. 엔티티 매니저를 만들면 내부에 영속성 컨텍스트도 함께 만들어 진다. 이 영속성 컨텍스트는 엔티티 매니저를 통해 접근할 수 있다.
영속성 컨텍스트는 객체를 보관하는 역할을 한다. 1차 캐시, 동일성 보장, 트랜잭션의 쓰기지연, 변경 감지, 지연 로딩 등을 사용할 수 있다.
영속성 컨텍스트에 저장한 엔티티는 플러시 시점에 디비에 반영되며 보통 트랜잭션 커밋 시점에 플러시된다.
영속성 컨텍스트가 관리하는 엔티티를 영속상태의엔티티라 하는데, 영속상태의엔티티를 더 이상 관리하지 못하면 준영속 상태가 된다. 이는 영속성 컨텍스트의 기능을 사용할 수 없다.





