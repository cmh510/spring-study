# Spring 입문 - 스프링 빈과 의존성 주입, 웹 MVC

## 1. 스프링 컨테이너와 의존성 주입(DI)

### 스프링 컨테이너와 스프링 빈

**스프링 컨테이너(Spring Container)**는 애플리케이션에서 사용하는 객체를 생성하고 관리하며, 객체 사이의 의존관계를 연결하는 역할을 한다.

스프링 컨테이너가 관리하는 객체를 **스프링 빈(Spring Bean)**이라고 한다.

예를 들어 회원 관리 기능은 다음과 같은 의존관계를 가진다.

```text
MemberController
       ↓
MemberService
       ↓
MemberRepository
       ↓
MemoryMemberRepository
```

Controller는 Service를 사용하고, Service는 Repository를 사용한다.

스프링 컨테이너는 등록된 빈을 관리하고 필요한 객체를 연결해 준다.

### 의존성 주입(DI)

DI(Dependency Injection)는 객체가 필요한 의존성을 내부에서 직접 생성하지 않고 외부에서 전달받도록 구성하는 방식이다.

**생성자 주입 예제**

```java
private final MemberService memberService;

public MemberController(MemberService memberService) {
    this.memberService = memberService;
}
```

`MemberController`는 `MemberService` 객체를 직접 생성하지 않고 생성자를 통해 전달받는다.

`MemberController`와 `MemberService`가 스프링 빈으로 등록되어 있다면, 스프링 컨테이너가 필요한 의존성을 찾아 주입할 수 있다.

생성자가 하나뿐인 경우 `@Autowired`를 생략해도 생성자 주입이 적용된다.

**DI를 사용하는 이유**

- 객체 생성과 의존관계 연결을 분리할 수 있다.
- 구현체를 변경할 때 수정 범위를 줄일 수 있다.
- 테스트에서 필요한 객체를 직접 주입할 수 있다.
- 클래스 사이의 결합도를 낮추는 데 도움이 된다.

---

## 2. 스프링 빈 등록 방법

스프링 빈은 크게 **컴포넌트 스캔을 이용한 자동 등록**과 **Java 설정을 이용한 직접 등록** 방식으로 관리할 수 있다.

### 2.1. 컴포넌트 스캔과 자동 등록

Spring은 컴포넌트 스캔을 통해 특정 어노테이션이 붙은 클래스를 찾아 빈으로 등록할 수 있다.

```java
@Controller
public class MemberController {
    // ...
}

@Service
public class MemberService {
    // ...
}

@Repository
public class MemoryMemberRepository implements MemberRepository {
    // ...
}
```

| 어노테이션 | 역할 |
|---|---|
| `@Component` | 컴포넌트 스캔 대상 지정 |
| `@Controller` | 웹 요청을 처리하는 Controller |
| `@Service` | 비즈니스 로직을 담당하는 Service |
| `@Repository` | 데이터 접근을 담당하는 Repository |

`@Controller`, `@Service`, `@Repository`는 내부적으로 `@Component`를 포함하므로 컴포넌트 스캔 대상이 된다.

Spring Boot의 `@SpringBootApplication`에는 컴포넌트 스캔 설정이 포함되어 있다.

기본적으로 시작 클래스가 위치한 패키지와 그 하위 패키지를 검색하므로, 관련 클래스를 해당 범위에 배치해야 자동 등록할 수 있다.

### 2.2. Java 설정을 이용한 직접 등록

`@Configuration`과 `@Bean`을 이용하면 스프링 빈을 직접 등록할 수 있다.

```java
@Configuration
public class SpringConfig {

    @Bean
    public MemberService memberService() {
        return new MemberService(memberRepository());
    }

    @Bean
    public MemberRepository memberRepository() {
        return new MemoryMemberRepository();
    }
}
```

- `@Configuration`: 스프링 빈 설정을 정의하는 클래스에 사용한다.
- `@Bean`: 메서드에서 반환한 객체를 스프링 빈으로 등록한다.

`memberService()`는 `MemberRepository`를 전달받아 `MemberService`를 생성한다.

`memberRepository()`는 `MemoryMemberRepository` 객체를 생성해 `MemberRepository` 타입의 빈으로 등록한다.

이러한 방식은 Repository 구현체를 변경할 때 유용하다.

예를 들어 메모리 저장소를 다른 저장 기술로 교체한다면, 설정에서 새로운 Repository 구현체를 등록할 수 있다.

Service는 여전히 `MemberRepository` 인터페이스에 의존하므로 비즈니스 로직을 수정할 필요가 줄어든다.

자동 등록 방식에서 직접 등록 방식으로 변경할 때는 기존 구현체의 컴포넌트 등록 어노테이션을 정리하여 같은 타입의 빈이 불필요하게 중복되지 않도록 해야 한다.

### 2.3. 스프링 빈과 싱글톤

스프링 빈은 기본적으로 **싱글톤(Singleton)** 범위로 관리된다.

따라서 동일한 스프링 컨테이너에서 하나의 빈을 여러 곳에 주입받으면 일반적으로 같은 객체를 공유한다.

다만 다음 두 가지는 구분해야 한다.

- `new MemberService(...)`: Java 코드에서 직접 객체를 생성한다.
- 스프링 빈: 스프링 컨테이너가 생성하고 관리하는 객체이다.

직접 `new`로 생성한 객체가 자동으로 스프링 빈이 되는 것은 아니다.

또한 싱글톤 빈과 `static` 필드는 서로 다른 개념이다. 싱글톤은 컨테이너가 관리하는 빈의 범위이고, `static` 필드는 클래스에 속하는 데이터를 의미한다.

---

## 3. Spring MVC를 이용한 회원 관리

앞에서 구현한 `MemberService`와 `MemberRepository`를 이용해 회원 등록과 조회 기능을 웹에서 사용할 수 있도록 구현했다.

주요 기능은 다음과 같다.

- 홈 화면 표시
- 회원 등록 화면 표시
- 회원 등록 요청 처리
- 전체 회원 목록 조회

### 3.1. 홈 화면

```java
@Controller
public class HomeController {

    @GetMapping("/")
    public String home() {
        return "home";
    }
}
```

브라우저에서 `/` 경로로 GET 요청을 보내면 `home()` 메서드가 호출된다.

반환한 `"home"`은 View의 이름이며, Thymeleaf 설정에 따라 `templates/home.html`을 찾아 HTML 화면을 생성한다.

이처럼 `/`에 매핑된 Controller가 존재하면 기본 정적 `index.html`을 제공하는 방식보다 해당 Controller의 처리가 우선한다.

### 3.2. 회원 등록 - GET 요청

```java
@GetMapping("/members/new")
public String createForm() {
    return "members/createMemberForm";
}
```

`GET /members/new` 요청은 회원 등록 화면을 표시한다.

Controller가 View 이름을 반환하면 Thymeleaf가 해당 템플릿을 이용해 HTML을 생성한다.

### 3.3. 회원 등록 - POST 요청

```java
@PostMapping("/members/new")
public String create(MemberForm form) {

    Member member = new Member();
    member.setName(form.getName());

    memberService.join(member);

    return "redirect:/";
}
```

회원 등록 화면에서 입력한 데이터는 POST 요청을 통해 서버로 전달된다.

`MemberForm`은 사용자 입력값을 받기 위한 객체로, 실습에서는 `name` 필드와 Getter/Setter를 가진다.

Spring MVC는 요청 데이터를 `MemberForm` 객체에 바인딩하고 Controller 메서드에 전달한다.

**회원 등록 처리 과정**

1. 사용자가 회원 이름을 입력하고 등록 요청을 보낸다.
2. `@PostMapping`에 의해 `create()` 메서드가 호출된다.
3. 전달받은 `MemberForm`에서 이름을 가져온다.
4. 새로운 `Member` 객체를 생성하고 이름을 설정한다.
5. `memberService.join(member)`로 회원가입을 처리한다.
6. `redirect:/`을 반환하여 홈 화면으로 이동하도록 응답한다.

실제 회원가입과 중복 회원 검사 등의 비즈니스 로직은 Controller가 아닌 Service에서 처리한다.

### GET과 POST의 차이

| 구분 | GET | POST |
|---|---|---|
| 주된 목적 | 데이터 조회 | 데이터 제출 및 처리 |
| 회원 관리 예제 | 회원 등록 화면 조회 | 회원 등록 요청 처리 |
| 어노테이션 | `@GetMapping` | `@PostMapping` |

같은 `/members/new` 경로라도 HTTP 메서드가 다르면 서로 다른 Controller 메서드에 매핑할 수 있다.

### 3.4. 회원 목록 조회

```java
@GetMapping("/members")
public String list(Model model) {

    List<Member> members = memberService.findMembers();

    model.addAttribute("members", members);

    return "members/memberList";
}
```

`GET /members` 요청을 처리하며, 회원 목록을 화면에 전달한다.

**처리 과정**

1. Controller가 `memberService.findMembers()`를 호출한다.
2. Service가 Repository를 통해 전체 회원을 조회한다.
3. 조회한 회원 목록을 `Model`에 저장한다.
4. `"members/memberList"` View를 반환한다.
5. Thymeleaf가 회원 목록을 이용해 HTML 화면을 생성한다.

`Model`은 Controller에서 View로 데이터를 전달하는 역할을 한다.

---

## 4. 회원 관리 기능의 전체 흐름

회원 관리 기능은 각 계층이 자신의 역할에 집중하도록 구성했다.

```text
브라우저 요청
     ↓
Controller
     ↓
Service
     ↓
Repository
     ↓
데이터 저장소
```

| 계층 | 담당 역할 |
|---|---|
| Controller | HTTP 요청 처리, 데이터 전달, View 반환 |
| Service | 회원가입, 중복 검사 등 비즈니스 로직 |
| Repository | 회원 데이터 저장 및 조회 |
| Domain | 회원 데이터 표현 |

예를 들어 회원가입 요청은 다음과 같이 처리된다.

```text
POST /members/new
       ↓
MemberController
       ↓
MemberService.join()
       ↓
MemberRepository.save()
       ↓
MemoryMemberRepository
       ↓
메모리에 회원 저장
```

처리가 완료되면 결과가 Controller로 전달되고, Controller는 리다이렉트 또는 View 반환 등의 방식으로 HTTP 응답을 구성한다.

이러한 계층 분리를 통해 웹 요청 처리, 비즈니스 로직, 데이터 접근의 책임을 구분할 수 있다.

---

## 5. 핵심 정리

- **스프링 컨테이너**는 객체를 생성하고 관리하며 의존관계를 연결한다.
- **스프링 빈**은 스프링 컨테이너가 관리하는 객체이며, 기본적으로 싱글톤 범위로 관리된다.
- **DI(의존성 주입)**는 필요한 객체를 외부에서 전달받는 방식으로, 클래스 사이의 결합도를 낮추는 데 도움이 된다.
- **생성자 주입**은 생성자를 통해 의존성을 전달하며, 생성자가 하나라면 `@Autowired`를 생략할 수 있다.
- **컴포넌트 스캔**은 `@Component`, `@Controller`, `@Service`, `@Repository` 등이 붙은 클래스를 찾아 자동으로 빈을 등록한다.
- **`@Configuration`과 `@Bean`**을 사용하면 Java 설정에서 스프링 빈을 직접 등록할 수 있다.
- **Spring MVC**에서는 Controller가 HTTP 요청을 받고, Service가 비즈니스 로직을 처리하며, Repository가 데이터를 저장하고 조회한다.
- **`@GetMapping`과 `@PostMapping`**은 HTTP 메서드에 따라 요청을 서로 다른 메서드에 연결한다.
- **`Model`**은 Controller에서 View로 데이터를 전달하는 역할을 한다.
- **계층 분리와 의존성 주입**을 함께 사용하면 저장 기술 변경이나 테스트 시 객체 구성을 유연하게 관리할 수 있다.