# Spring 입문 - AOP와 전체 핵심 정리

## 1. AOP의 개념과 필요성

### 핵심 관심 사항과 공통 관심 사항

회원 관리 애플리케이션에서 회원가입과 회원 조회 메서드의 실행 시간을 측정한다고 가정한다.

AOP를 적용하지 않으면 각 메서드에 다음과 같은 코드를 직접 작성해야 한다.

```java
long start = System.currentTimeMillis();

try {
    // 회원가입 또는 회원 조회 로직
} finally {
    long elapsed = System.currentTimeMillis() - start;
    System.out.println(elapsed + "ms");
}
```

이 방식은 다음과 같은 문제가 있다.

- 회원 관리 로직과 실행 시간 측정 코드가 섞인다.
- 여러 메서드에 동일한 코드가 반복된다.
- 시간 측정 방식을 변경할 때 여러 메서드를 수정해야 한다.

이처럼 애플리케이션의 기능은 **핵심 관심 사항**과 **공통 관심 사항**으로 구분할 수 있다.

| 구분 | 의미 | 예시 |
|---|---|---|
| 핵심 관심 사항 | 애플리케이션의 본래 목적을 수행하는 기능 | 회원가입, 회원 조회 |
| 공통 관심 사항 | 여러 기능에 공통으로 적용되는 기능 | 실행 시간 측정, 로깅 |

### AOP란?

**AOP(Aspect-Oriented Programming, 관점 지향 프로그래밍)**는 공통 관심 사항을 핵심 비즈니스 로직과 분리하여 관리하는 프로그래밍 방식이다.

Spring AOP를 이용하면 시간 측정 기능을 별도의 클래스로 작성하고, 필요한 메서드에 공통으로 적용할 수 있다.

이를 통해 비즈니스 로직의 변경을 최소화하면서 공통 기능을 관리할 수 있다.

---

## 2. Spring AOP 구현

### 시간 측정 AOP

이번 실습에서는 `TimeTraceAop` 클래스를 이용해 메서드 실행 시간을 측정했다.

```java
@Aspect
@Component
public class TimeTraceAop {

    @Around("execution(* hello.hellospring..*(..))")
    public Object execute(ProceedingJoinPoint joinPoint) throws Throwable {

        long start = System.currentTimeMillis();
        System.out.println("START: " + joinPoint);

        try {
            return joinPoint.proceed();
        } finally {
            long elapsed = System.currentTimeMillis() - start;
            System.out.println("END: " + joinPoint + " " + elapsed + "ms");
        }
    }
}
```

### 주요 어노테이션 및 구성 요소

| 구성 요소 | 역할 |
|---|---|
| `@Aspect` | 공통 관심 사항을 구현한 AOP 클래스 지정 |
| `@Component` | 클래스를 스프링 빈으로 등록 |
| `@Around` | 대상 메서드의 실행 전후에 공통 로직 적용 |
| `ProceedingJoinPoint` | 대상 메서드의 호출 정보를 제공하고 실행을 제어 |
| `proceed()` | 실제 대상 메서드를 실행 |
| `finally` | 정상 종료와 예외 발생 여부에 관계없이 시간 측정 마무리 |

### AOP 실행 과정

1. AOP 적용 대상 메서드가 호출된다.
2. `@Around`로 지정한 공통 로직이 실행된다.
3. 시작 시간을 기록한다.
4. `joinPoint.proceed()`를 호출해 실제 메서드를 실행한다.
5. 대상 메서드가 종료되면 실행 시간을 계산하고 출력한다.

`joinPoint.proceed()`의 반환값을 그대로 반환하므로 대상 메서드의 결과를 호출한 쪽에 전달할 수 있다.

또한 `finally` 블록을 사용했기 때문에 대상 메서드에서 예외가 발생하더라도 실행 시간 측정 코드가 실행된다.

### 포인트컷(Pointcut)

```java
@Around("execution(* hello.hellospring..*(..))")
```

`@Around`에 지정한 표현식은 AOP를 적용할 메서드를 선택하는 조건이다.

`execution(* hello.hellospring..*(..))`은 `hello.hellospring` 패키지와 하위 패키지에 정의된 메서드 실행을 폭넓게 선택하는 표현식이다.

다만 Spring AOP는 프록시 기반으로 동작하므로, 표현식에 일치하는 모든 Java 메서드 호출에 무조건 적용되는 것은 아니다. 실제 적용에는 스프링 빈 여부와 프록시를 통한 호출 여부 등이 영향을 준다.

---

## 3. AOP와 프록시(Proxy)

### 프록시의 역할

Spring AOP는 일반적으로 **프록시(Proxy) 객체**를 이용해 공통 기능을 적용한다.

프록시는 실제 객체를 대신하여 요청을 받고, 필요한 부가 기능을 수행한 뒤 실제 객체의 메서드를 호출한다.

**AOP 적용 전**

```text
MemberController
       ↓
MemberService
   (실제 객체)
```

**AOP 적용 후**

```text
MemberController
       ↓
  프록시 객체
       ↓
  시간 측정 시작
       ↓
MemberService
   (실제 객체)
       ↓
  시간 측정 종료
```

Spring 컨테이너가 AOP 프록시를 생성하면, 다른 빈에서 대상 객체를 주입받을 때 프록시 객체가 주입될 수 있다.

프록시는 메서드 호출을 가로채 공통 로직을 실행하고, 필요한 시점에 실제 대상 메서드를 호출한다.

### 프록시를 사용하는 이유

- 실제 비즈니스 로직을 수정하지 않고 공통 기능을 추가할 수 있다.
- 여러 메서드에서 사용하는 공통 로직을 한곳에서 관리할 수 있다.
- 시간 측정이나 로깅 등의 부가 기능을 핵심 로직과 분리할 수 있다.

Spring AOP는 프록시를 통한 메서드 호출에 적용되므로, 같은 객체 내부에서 자기 자신의 메서드를 직접 호출하는 경우에는 AOP가 적용되지 않을 수 있다.

**핵심은 프록시가 실제 객체의 호출을 중간에서 처리하여 공통 관심 사항을 실행한다는 점이다.**

---

## 4. Spring 입문 과정의 전체 구조

이번 강의에서는 회원 관리 애플리케이션을 구현하면서 Spring의 주요 기능을 단계적으로 학습했다.

### 웹 요청부터 데이터 저장까지

```text
클라이언트
    ↓
HTTP 요청
    ↓
Controller
    ↓
Service
    ↓
Repository
    ↓
데이터 저장소
```

| 구성 요소 | 역할 |
|---|---|
| Controller | HTTP 요청 처리 및 응답 구성 |
| Service | 회원가입, 중복 검사 등 비즈니스 로직 |
| Repository | 데이터 저장 및 조회 |
| Domain | 회원 데이터 표현 |

각 계층의 책임을 분리하여 웹 요청 처리, 비즈니스 로직, 데이터 접근 기능을 구분했다.

### 주요 학습 내용

**1. Spring MVC와 API**

- 정적 콘텐츠, 템플릿 기반 MVC 응답, API 응답 방식을 비교했다.
- `@GetMapping`, `@PostMapping`으로 HTTP 요청을 처리했다.
- `Model`과 Thymeleaf를 이용해 HTML 화면을 생성했다.
- `@ResponseBody`를 이용해 문자열과 JSON 데이터를 반환했다.

**2. 스프링 빈과 의존성 주입**

- 스프링 컨테이너가 객체를 생성하고 관리하는 구조를 학습했다.
- 컴포넌트 스캔과 `@Bean`을 이용한 빈 등록 방식을 비교했다.
- 생성자 주입으로 Controller, Service, Repository 사이의 의존관계를 연결했다.

**3. Repository와 데이터 접근 기술**

- `MemberRepository` 인터페이스를 이용해 저장소 역할과 구현을 분리했다.
- 메모리 저장소에서 JDBC, JdbcTemplate, JPA, Spring Data JPA로 구현 기술을 변경했다.
- Repository 구현체를 교체해도 Service의 비즈니스 로직을 유지할 수 있다는 점을 확인했다.

**4. 테스트와 트랜잭션**

- JUnit과 AssertJ를 이용해 회원가입 및 중복 회원가입을 검증했다.
- `@BeforeEach`, `@AfterEach`로 테스트 환경을 관리했다.
- `@SpringBootTest`를 이용해 Spring 컨테이너와 데이터베이스를 사용하는 통합 테스트를 작성했다.
- `@Transactional`을 통해 트랜잭션을 관리하고 테스트 데이터의 롤백을 확인했다.

**5. AOP**

- 핵심 관심 사항과 공통 관심 사항을 구분했다.
- `@Aspect`, `@Around`를 이용해 실행 시간 측정 기능을 구현했다.
- 프록시를 통해 비즈니스 로직의 수정 없이 공통 기능을 적용하는 구조를 학습했다.

---

## 5. 핵심 정리

- **AOP**는 실행 시간 측정이나 로깅 등의 공통 관심 사항을 핵심 비즈니스 로직과 분리하는 방식이다.
- **`@Aspect`**는 AOP 기능을 정의하고, **`@Around`**는 대상 메서드 실행 전후에 공통 로직을 적용한다.
- **`ProceedingJoinPoint.proceed()`**는 실제 대상 메서드를 실행하는 역할을 한다.
- **포인트컷(Pointcut)**은 공통 로직을 적용할 메서드를 선택하는 조건이다.
- **Spring AOP**는 일반적으로 프록시 객체를 이용해 메서드 호출을 가로채고 공통 기능을 실행한다.
- **Controller, Service, Repository**는 각각 웹 요청 처리, 비즈니스 로직, 데이터 접근의 책임을 가진다.
- **스프링 컨테이너와 DI**는 객체의 생성 및 의존관계를 관리하여 계층 사이의 결합도를 낮추는 데 도움이 된다.
- **Repository 인터페이스**를 이용하면 데이터 접근 기술을 변경할 때 Service의 수정 범위를 줄일 수 있다.
- **JUnit과 Spring 통합 테스트**는 개별 기능과 여러 구성 요소의 연동 동작을 검증하는 데 사용한다.
- **계층 분리, 의존성 주입, 테스트, AOP**는 애플리케이션의 유지보수성과 확장성을 높이기 위한 중요한 개념이다.