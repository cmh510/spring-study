# Spring 입문 - DB 접근 기술과 통합 테스트

## 1. 데이터 접근 기술과 Repository 구조

### 데이터베이스를 사용하는 이유

기존 `MemoryMemberRepository`는 `HashMap`에 회원 데이터를 저장했다.

하지만 메모리 저장소는 애플리케이션이 종료되면 데이터가 사라지므로, 데이터를 지속적으로 보관하려면 데이터베이스가 필요하다.

이번 실습에서는 다음과 같은 순서로 데이터 접근 기술을 변경했다.

```text
MemoryMemberRepository
        ↓
JdbcMemberRepository
        ↓
JdbcTemplateMemberRepository
        ↓
JpaMemberRepository
        ↓
SpringDataJpaMemberRepository
```

각 구현체는 동일한 `MemberRepository` 인터페이스를 사용한다.

```java
public interface MemberRepository {

    Member save(Member member);

    Optional<Member> findById(Long id);

    Optional<Member> findByName(String name);

    List<Member> findAll();
}
```

`MemberService`는 구체적인 저장소 구현체가 아닌 `MemberRepository` 인터페이스에 의존한다.

따라서 **Repository 구현체를 교체하더라도 Service의 비즈니스 로직은 대부분 유지할 수 있다.**

이 구조는 인터페이스를 이용한 역할과 구현의 분리, 의존성 주입(DI)의 장점을 보여준다.

---

## 2. H2 데이터베이스 연결

### H2 데이터베이스

H2는 Java 기반의 경량 관계형 데이터베이스로, 이번 강의에서는 개발 및 테스트 목적으로 사용했다.

회원 정보를 저장하기 위한 테이블을 생성하고, Spring Boot 애플리케이션에서 해당 데이터베이스에 접근하도록 설정했다.

### 데이터베이스 연결 설정

`application.properties`에서 데이터베이스 연결 정보를 설정한다.

```properties
spring.datasource.url=jdbc:h2:tcp://localhost/~/test
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
```

| 설정 | 역할 |
|---|---|
| `spring.datasource.url` | 데이터베이스 접속 주소 |
| `spring.datasource.driver-class-name` | JDBC 드라이버 |
| `spring.datasource.username` | 데이터베이스 사용자 이름 |
| `spring.datasource.password` | 데이터베이스 비밀번호 |

위 설정은 H2의 `sa` 계정에 비밀번호를 지정하지 않은 실습 환경을 기준으로 한다.

`jdbc:h2:tcp://localhost/~/test`는 TCP 방식을 사용하므로 H2 데이터베이스 서버가 실행 중이어야 한다.

프로젝트의 `sql/ddl.sql`에는 테이블 생성 SQL을 보관했다. 해당 파일을 프로젝트에 저장하는 것만으로 SQL이 자동 실행되는 것은 아니다.

---

## 3. JDBC와 JdbcTemplate

### 3.1. 순수 JDBC

JDBC(Java Database Connectivity)는 Java 애플리케이션에서 관계형 데이터베이스에 접근하기 위한 표준 API이다.

순수 JDBC로 데이터를 조회하는 과정은 다음과 같다.

1. `DataSource`를 통해 데이터베이스 연결을 얻는다.
2. `PreparedStatement`에 SQL과 필요한 파라미터를 설정한다.
3. SQL을 실행한다.
4. `ResultSet`에서 조회 결과를 읽는다.
5. 사용한 데이터베이스 연결과 자원을 정리한다.

주요 API는 다음과 같다.

| API | 역할 |
|---|---|
| `DataSource` | DB 연결을 얻기 위한 수단 |
| `Connection` | DB 연결을 표현 |
| `PreparedStatement` | SQL과 파라미터를 설정하고 실행 |
| `ResultSet` | SQL 조회 결과를 읽음 |

Spring의 트랜잭션 관리와 연동할 때는 `DataSourceUtils` 등을 이용해 연결을 관리할 수 있다.

순수 JDBC는 데이터베이스에 접근하는 과정을 직접 제어할 수 있지만, 연결 관리와 예외 처리, 자원 정리 등 반복적인 코드가 많다는 단점이 있다.

### 3.2. Spring JdbcTemplate

`JdbcTemplate`은 JDBC를 더 편리하게 사용할 수 있도록 Spring이 제공하는 데이터 접근 기술이다.

JDBC에서 반복적으로 작성하던 연결 관리, 자원 정리, 예외 처리 등의 코드를 줄여준다.

```java
public JdbcTemplateMemberRepository(DataSource dataSource) {
    this.jdbcTemplate = new JdbcTemplate(dataSource);
}
```

`JdbcTemplate`은 전달받은 `DataSource`를 이용해 데이터베이스에 접근한다.

**순수 JDBC와 JdbcTemplate의 차이**

| 순수 JDBC | JdbcTemplate |
|---|---|
| 연결 및 자원 관리를 직접 처리 | 반복적인 관리 작업을 대신 처리 |
| SQL 실행 결과를 직접 처리 | 결과 처리에 편의 기능 제공 |
| 반복 코드가 많음 | 코드가 간결해짐 |

단, **JdbcTemplate을 사용하더라도 SQL은 개발자가 직접 작성해야 한다.**

---

## 4. Spring 통합 테스트

### 4.1. 통합 테스트의 목적

기존 회원 관리 테스트에서는 `MemoryMemberRepository`를 직접 생성하여 비즈니스 로직을 검증했다.

통합 테스트에서는 **실제 Spring 컨테이너와 데이터베이스를 사용하여 여러 구성 요소가 함께 정상적으로 동작하는지 확인**한다.

### 4.2. 통합 테스트 코드

```java
@SpringBootTest
@Transactional
class MemberServiceIntegrationTest {

    @Autowired
    MemberService memberService;

    @Autowired
    MemberRepository memberRepository;

    @Test
    void 회원가입() {
        // given
        Member member = new Member();
        member.setName("hello");

        // when
        Long savedId = memberService.join(member);

        // then
        Member found = memberRepository.findById(savedId).get();
        assertThat(found.getName()).isEqualTo("hello");
    }
}
```

**주요 어노테이션**

| 어노테이션 | 역할 |
|---|---|
| `@SpringBootTest` | Spring Boot 애플리케이션 컨텍스트를 생성하여 테스트 |
| `@Autowired` | Spring 컨테이너에서 관리하는 빈을 주입 |
| `@Transactional` | 테스트를 트랜잭션 안에서 실행하고 기본적으로 종료 후 롤백 |

### 4.3. 테스트와 트랜잭션

데이터베이스를 사용하는 테스트는 회원 데이터를 실제로 저장할 수 있다.

이 데이터가 남아 있으면 다른 테스트에 영향을 주거나 중복 회원가입 등의 문제가 발생할 수 있다.

Spring의 테스트 환경에서 `@Transactional`을 사용하면 일반적으로 다음과 같이 동작한다.

```text
테스트 시작
    ↓
트랜잭션 시작
    ↓
회원 저장 및 조회
    ↓
테스트 검증
    ↓
트랜잭션 롤백
```

테스트가 정상적으로 완료되어도 기본적으로 트랜잭션을 롤백하므로, 테스트 과정에서 변경한 데이터가 DB에 남지 않도록 할 수 있다.

이는 메모리 저장소 테스트에서 `@AfterEach`로 데이터를 비우는 것과 목적은 비슷하지만, 실제 처리 방식은 다르다.

---

## 5. JPA

### 5.1. JPA란?

JPA(Java Persistence API)는 Java 객체와 관계형 데이터베이스를 연결하기 위한 **ORM(Object-Relational Mapping) 표준**이다.

ORM은 객체와 관계형 데이터베이스의 테이블을 매핑하여 데이터를 다루는 기술이다.

JPA를 사용하면 반복적인 JDBC 코드를 직접 작성하지 않고, Java 객체를 중심으로 데이터를 저장하고 조회할 수 있다.

JPA는 표준 명세이며, Hibernate는 이를 구현한 대표적인 기술이다.

### 5.2. 엔티티 매핑

```java
@Entity
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // Getter, Setter
}
```

| 어노테이션 | 역할 |
|---|---|
| `@Entity` | JPA가 관리하는 엔티티 클래스 지정 |
| `@Id` | 엔티티의 기본키 지정 |
| `@GeneratedValue` | 기본키 생성 전략 설정 |
| `GenerationType.IDENTITY` | DB의 자동 증가 기능 등을 이용해 ID 생성 |

Spring Boot 4 실습 환경에서는 JPA 관련 어노테이션을 `jakarta.persistence` 패키지에서 사용한다.

### 5.3. EntityManager

`EntityManager`는 JPA에서 엔티티를 관리하고 데이터베이스 작업을 수행하는 주요 인터페이스이다.

**회원 저장**

```java
@Override
public Member save(Member member) {
    em.persist(member);
    return member;
}
```

`persist()`는 엔티티를 영속성 컨텍스트에서 관리하도록 한다. 실제 INSERT 실행 시점은 ID 생성 전략이나 영속성 컨텍스트의 동작에 따라 달라질 수 있다.

**회원 조회**

```java
@Override
public Optional<Member> findById(Long id) {
    return Optional.ofNullable(em.find(Member.class, id));
}
```

`find()`는 엔티티 타입과 기본키를 이용해 조회한다.

회원 이름과 같이 기본키가 아닌 조건으로 조회할 때는 JPQL을 사용할 수 있다.

### 5.4. 트랜잭션

데이터베이스의 트랜잭션은 여러 작업을 하나의 작업 단위로 묶어 처리하는 기능이다.

Spring에서는 `@Transactional`을 통해 선언적으로 트랜잭션을 관리할 수 있다.

```java
@Transactional
public class MemberService {
    // 회원가입 및 회원 조회
}
```

일반적인 기본 설정에서 트랜잭션이 정상적으로 완료되면 커밋되고, 처리 중 `RuntimeException`이나 `Error`가 발생하면 롤백된다.

**Service와 테스트에서 사용하는 `@Transactional`은 목적이 다르다.**

- **Service:** 비즈니스 로직의 트랜잭션을 관리한다.
- **통합 테스트:** 테스트 중 변경한 데이터를 기본적으로 롤백하여 테스트 독립성을 유지한다.

---

## 6. Spring Data JPA

Spring Data JPA는 JPA를 기반으로 Repository 구현을 더 편리하게 작성할 수 있도록 지원하는 기술이다.

JPA에서는 `EntityManager`를 이용해 Repository 구현 코드를 직접 작성했지만, Spring Data JPA에서는 인터페이스를 선언하는 것만으로 기본적인 데이터 접근 기능을 사용할 수 있다.

### Repository 인터페이스

```java
public interface SpringDataJpaMemberRepository
        extends JpaRepository<Member, Long>, MemberRepository {

    Optional<Member> findByName(String name);
}
```

- `JpaRepository<Member, Long>`: 엔티티 타입은 `Member`, 기본키 타입은 `Long`임을 나타낸다.
- `JpaRepository`는 기본적인 저장, 조회, 삭제 등의 기능을 제공한다.
- `findByName()`은 메서드 이름을 분석하여 조회 기능을 생성할 수 있다.
- Spring Data JPA가 Repository 구현 객체를 생성하고 Spring 빈으로 등록한다.

이 방식을 이용하면 기본적인 CRUD 메서드를 직접 구현하는 코드를 크게 줄일 수 있다.

### Repository 구현체 교체

`SpringConfig`에서 사용할 Repository를 주입받아 `MemberService`에 전달하도록 구성할 수 있다.

```java
@Bean
public MemberService memberService(MemberRepository memberRepository) {
    return new MemberService(memberRepository);
}
```

Spring Data JPA가 등록한 Repository 빈을 주입받도록 구성하면 Service는 별도의 수정 없이 새로운 데이터 접근 기술을 사용할 수 있다.

---

## 7. 데이터 접근 기술 비교

| 기술 | 핵심 특징 |
|---|---|
| 메모리 저장소 | `HashMap`을 이용한 임시 데이터 저장 |
| 순수 JDBC | SQL 실행, 연결 및 자원 관리를 직접 처리 |
| JdbcTemplate | JDBC의 반복 코드 감소, SQL은 직접 작성 |
| JPA | 객체와 테이블을 매핑하고 `EntityManager`로 데이터 처리 |
| Spring Data JPA | Repository 인터페이스를 기반으로 구현 코드 최소화 |

각 기술은 데이터베이스에 접근하는 방법과 개발자가 직접 작성해야 하는 코드의 범위가 다르다.

이번 실습에서는 같은 `MemberRepository` 인터페이스를 유지하면서 구현체를 변경해, **계층 분리와 의존성 주입을 통해 데이터 접근 기술을 교체할 수 있다는 점**을 확인했다.

---

## 8. 핵심 정리

- **Repository 인터페이스**를 이용하면 데이터 접근 기술이 변경되어도 Service의 비즈니스 로직을 유지하기 쉽다.
- **H2**는 실습에 사용한 관계형 데이터베이스이며, Spring Boot의 `application.properties`에서 연결 정보를 설정한다.
- **JDBC**는 Java에서 관계형 데이터베이스에 접근하기 위한 표준 API이다.
- **JdbcTemplate**은 JDBC의 반복적인 연결 관리와 자원 정리 등을 간소화하지만 SQL은 직접 작성해야 한다.
- **`@SpringBootTest`**는 Spring 컨테이너를 사용하는 통합 테스트를 지원한다.
- **테스트의 `@Transactional`**은 기본적으로 테스트 종료 후 변경 사항을 롤백하여 데이터가 남지 않도록 한다.
- **JPA**는 객체와 관계형 데이터베이스를 매핑하는 ORM 표준이며, `EntityManager`를 통해 엔티티를 관리한다.
- **Service의 `@Transactional`**은 비즈니스 로직의 트랜잭션을 관리한다.
- **Spring Data JPA**는 `JpaRepository`와 메서드 이름 기반 조회 기능 등을 통해 Repository 구현 코드를 줄여준다.
- **인터페이스와 DI**를 활용하면 저장 기술이 달라져도 애플리케이션의 핵심 비즈니스 로직을 비교적 유연하게 유지할 수 있다.