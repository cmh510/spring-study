# Spring 입문 - 회원 관리 백엔드와 테스트

## 1. 회원 관리 요구사항과 계층 구조

### 회원 관리 요구사항

Spring 입문 과정에서는 간단한 회원 관리 기능을 구현했다.

- 회원은 **ID와 이름**을 가진다.
- 회원 등록 및 조회 기능을 제공한다.
- 동일한 이름으로 중복 가입할 수 없다.
- 데이터 저장 기술이 확정되지 않았다는 가정하에 메모리 저장소를 먼저 사용한다.

### 애플리케이션 계층 구조

```text
Controller → Service → Repository → 데이터 저장소
                ↓
           Domain(Member)
```

| 계층 | 역할 | 예제 클래스 |
|---|---|---|
| Domain | 회원 데이터를 표현 | `Member` |
| Repository | 데이터 저장 및 조회 | `MemberRepository` |
| Service | 회원가입 등 비즈니스 로직 처리 | `MemberService` |
| Controller | 웹 요청 처리 | `MemberController` |

Controller는 이후 웹 MVC 실습에서 구현하며, 먼저 Domain, Repository, Service를 이용해 회원 관리 백엔드를 구성한다.

**계층을 분리하면 데이터 저장 방식이 변경되더라도 비즈니스 로직의 변경을 최소화할 수 있다.**

---

## 2. Domain과 Repository

### 2.1. Member 도메인 객체

`Member` 클래스는 회원의 데이터를 표현한다.

```java
public class Member {

    private Long id;
    private String name;

    // Getter, Setter
}
```

- `id`: 회원을 구분하기 위한 식별자
- `name`: 회원 이름

회원 ID는 Repository에 회원을 저장하는 과정에서 부여한다.

### 2.2. MemberRepository 인터페이스

Repository는 데이터 저장과 조회를 담당한다.

```java
public interface MemberRepository {

    Member save(Member member);

    Optional<Member> findById(Long id);

    Optional<Member> findByName(String name);

    List<Member> findAll();
}
```

| 메서드 | 역할 |
|---|---|
| `save()` | 회원 저장 |
| `findById()` | ID로 회원 조회 |
| `findByName()` | 이름으로 회원 조회 |
| `findAll()` | 전체 회원 조회 |

인터페이스를 사용하면 Service가 특정 저장 기술의 구현체에 직접 의존하지 않도록 구성할 수 있다.

예를 들어 메모리 저장소를 데이터베이스 기반 Repository로 교체하더라도 동일한 인터페이스를 구현한다면 Service의 변경을 줄일 수 있다.

### 2.3. MemoryMemberRepository

데이터베이스 대신 Java의 `HashMap`을 이용해 회원 데이터를 저장한다.

**저장소와 회원 등록**

```java
private static Map<Long, Member> store = new HashMap<>();
private static long sequence = 0L;

@Override
public Member save(Member member) {
    member.setId(++sequence);
    store.put(member.getId(), member);
    return member;
}
```

- `store`: 회원 ID를 Key, 회원 객체를 Value로 저장한다.
- `sequence`: 새로운 회원이 저장될 때마다 ID를 증가시킨다.
- `static`: 여러 `MemoryMemberRepository` 인스턴스가 동일한 저장소를 공유한다.

**ID로 회원 조회**

```java
@Override
public Optional<Member> findById(Long id) {
    return Optional.ofNullable(store.get(id));
}
```

`HashMap.get()`은 해당 Key가 존재하지 않으면 `null`을 반환할 수 있다.

`Optional.ofNullable()`은 조회 결과가 없을 가능성을 `Optional`로 표현한다.

**이름으로 회원 조회**

```java
@Override
public Optional<Member> findByName(String name) {
    return store.values().stream()
            .filter(member -> member.getName().equals(name))
            .findAny();
}
```

- `values()`: 저장된 회원 객체들을 가져온다.
- `stream()`: 회원 데이터를 순차적 또는 병렬로 처리할 수 있는 Stream을 생성한다.
- `filter()`: 입력한 이름과 일치하는 회원을 찾는다.
- `findAny()`: 조건에 맞는 요소 중 하나를 `Optional`로 반환한다.

`findAny()`는 첫 번째 요소를 반환한다고 보장하지 않으며, `HashMap` 역시 저장 순서를 보장하지 않는다.

**전체 회원 조회**

```java
@Override
public List<Member> findAll() {
    return new ArrayList<>(store.values());
}
```

저장된 회원들을 새로운 `ArrayList`에 담아 반환한다.

이 구현은 학습용 메모리 저장소이므로 애플리케이션이 종료되면 데이터가 유지되지 않으며, 동시성 문제도 고려하지 않았다.

---

## 3. MemberService와 의존성 주입(DI)

### 3.1. Service의 역할

Service는 회원가입과 같은 비즈니스 로직을 처리한다.

이번 실습에서는 회원가입 시 **동일한 이름의 회원이 존재하는지 확인하고, 중복이 없다면 저장**하도록 구현했다.

```java
public Long join(Member member) {

    validateDuplicateMember(member);
    memberRepository.save(member);

    return member.getId();
}

private void validateDuplicateMember(Member member) {
    memberRepository.findByName(member.getName())
            .ifPresent(m -> {
                throw new IllegalStateException("이미 존재하는 회원입니다.");
            });
}
```

**회원가입 처리 과정**

1. `join()`이 회원가입 요청을 처리한다.
2. `validateDuplicateMember()`가 같은 이름의 회원을 조회한다.
3. 기존 회원이 존재하면 `IllegalStateException`을 발생시킨다.
4. 중복이 없다면 Repository에 회원을 저장한다.
5. 저장된 회원의 ID를 반환한다.

`Optional.ifPresent()`는 값이 존재할 경우 전달한 람다식을 실행한다.

Service는 저장소의 내부 구현을 직접 처리하지 않고 Repository의 메서드를 호출한다.

### 3.2. 생성자 의존성 주입

처음에는 `MemberService` 내부에서 `MemoryMemberRepository` 객체를 직접 생성했다.

```java
private final MemberRepository memberRepository =
        new MemoryMemberRepository();
```

이 방식은 Service가 특정 구현체의 생성까지 직접 담당한다는 문제가 있다.

이를 개선하기 위해 외부에서 Repository 객체를 전달받는 **생성자 주입** 방식으로 변경했다.

```java
private final MemberRepository memberRepository;

public MemberService(MemberRepository memberRepository) {
    this.memberRepository = memberRepository;
}
```

객체를 생성하고 연결하는 코드는 다음과 같다.

```java
MemoryMemberRepository repository = new MemoryMemberRepository();
MemberService service = new MemberService(repository);
```

이러한 방식을 **의존성 주입(Dependency Injection, DI)**이라고 한다.

생성자 주입을 이용하면 다음과 같은 장점이 있다.

- Service가 Repository 구현체를 직접 생성하지 않는다.
- 동일한 Repository 객체를 Service와 테스트에서 사용할 수 있다.
- 메모리 저장소를 다른 Repository 구현체로 교체하기 쉽다.
- 테스트 환경에서 필요한 의존성을 직접 전달할 수 있다.

참고로 기존 코드에서 서로 다른 Repository 인스턴스를 생성했더라도 데이터가 공유되었던 이유는 `store`가 `static`으로 선언되어 있었기 때문이다.

**데이터 저장소를 공유하는 것과 동일한 Repository 객체를 사용하는 것은 서로 다른 개념이다.**

---

## 4. JUnit을 이용한 테스트

### 4.1. 테스트 코드의 목적

테스트 코드는 작성한 기능이 예상대로 동작하는지 자동으로 검증하기 위해 사용한다.

JUnit은 Java 테스트를 실행하는 프레임워크이며, AssertJ는 테스트 결과를 검증하기 위한 다양한 메서드를 제공한다.

이번 실습에서는 다음 기능을 테스트했다.

- 회원가입 및 회원 조회
- 동일한 이름의 회원가입 방지
- 메모리 Repository의 저장·조회 동작

테스트는 일반적으로 **Given → When → Then** 구조로 작성한다.

| 단계 | 의미 |
|---|---|
| Given | 테스트에 필요한 데이터와 조건 준비 |
| When | 검증할 기능 실행 |
| Then | 실행 결과가 예상과 일치하는지 확인 |

### 4.2. 회원가입 테스트

```java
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
```

- `@Test`: JUnit 테스트 메서드를 지정한다.
- `memberService.join()`: 회원가입 기능을 실행한다.
- `findById()`: 저장한 ID로 회원을 조회한다.
- `assertThat().isEqualTo()`: 실제 결과가 예상값과 일치하는지 검증한다.

`Optional.get()`은 값이 존재할 때 해당 값을 반환하지만, 비어 있다면 예외가 발생한다. 이 테스트에서는 저장한 회원이 반드시 조회되어야 한다는 전제로 사용했다.

### 4.3. 예외 발생 테스트

중복 회원가입을 방지하는 기능은 예외가 정상적으로 발생하는지 검증해야 한다.

```java
memberService.join(member1);

IllegalStateException e = assertThrows(
        IllegalStateException.class,
        () -> memberService.join(member2)
);

assertThat(e.getMessage())
        .isEqualTo("이미 존재하는 회원입니다.");
```

`member1`과 `member2`의 이름은 동일하게 설정한다.

`assertThrows()`는 실행한 코드에서 예상한 예외가 발생하는지 확인한다.

- 예상한 예외가 발생하면 테스트를 통과한다.
- 예외가 발생하지 않거나 다른 종류의 예외가 발생하면 테스트가 실패한다.

이를 이용해 정상적인 동작뿐 아니라 예외 상황도 자동으로 검증할 수 있다.

### 4.4. 테스트 전후 처리

메모리 저장소의 데이터가 테스트 사이에 남아 있다면 다른 테스트 결과에 영향을 줄 수 있다.

따라서 테스트가 실행되는 순서와 관계없이 독립적으로 동작하도록 구성해야 한다.

```java
@BeforeEach
void beforeEach() {
    memberRepository = new MemoryMemberRepository();
    memberService = new MemberService(memberRepository);
}

@AfterEach
void afterEach() {
    memberRepository.clearStore();
}
```

- `@BeforeEach`: 각 테스트 실행 전에 Repository와 Service 객체를 생성하고 의존관계를 연결한다.
- `@AfterEach`: 각 테스트 실행 후 저장소에 남아 있는 데이터를 정리한다.
- `clearStore()`: 메모리 저장소의 Map을 비워 다음 테스트에 영향을 주지 않도록 한다.

특히 메모리 저장소의 `store`는 `static`이므로 Repository 객체를 새로 생성하더라도 기존 데이터가 남을 수 있다.

**테스트는 다른 테스트의 실행 여부나 순서에 영향을 받지 않도록 독립적으로 작성하는 것이 중요하다.**

---

## 5. 핵심 정리

- **Domain**은 회원과 같은 핵심 데이터를 표현하고, **Repository**는 데이터 저장과 조회를 담당한다.
- **Service**는 중복 회원가입 검사와 같은 비즈니스 로직을 처리한다.
- **Repository 인터페이스**를 사용하면 저장소 구현체를 변경할 때 Service의 수정 범위를 줄일 수 있다.
- **`Optional`**은 값이 존재하지 않을 가능성을 표현하며, `ofNullable()`, `ifPresent()` 등을 이용해 결과를 처리할 수 있다.
- **생성자 의존성 주입(DI)**은 필요한 객체를 외부에서 전달받는 방식으로, 구현체 교체와 테스트를 용이하게 한다.
- **JUnit**은 테스트를 실행하고, **AssertJ**는 실행 결과를 검증하는 데 사용한다.
- **`assertThrows()`**를 이용하면 예상한 예외가 발생하는지 확인할 수 있다.
- **`@BeforeEach`와 `@AfterEach`**는 테스트 실행 전후의 준비 및 정리 작업을 담당한다.
- **테스트 독립성**을 유지하려면 테스트 사이에 공유되는 데이터나 상태를 적절하게 초기화해야 한다.