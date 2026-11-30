# Spring 입문 - 프로젝트 환경 설정과 웹 개발 기초

## 1. Spring과 Spring Boot

### Spring Framework

Spring Framework는 Java 기반 애플리케이션 개발을 지원하는 프레임워크이다.

객체 관리, 의존성 주입(DI), 웹 개발, 데이터 접근 등 다양한 기능을 제공하며, 개발자가 비즈니스 로직에 집중할 수 있도록 돕는다.

### Spring Boot

Spring Boot는 Spring을 기반으로 애플리케이션을 더 쉽고 빠르게 개발할 수 있도록 지원한다.

주요 특징은 다음과 같다.

- **자동 설정(Auto Configuration):** 의존성과 환경에 따라 필요한 설정을 자동으로 구성한다.
- **내장 웹 서버:** Tomcat 등의 웹 서버를 내장하여 별도의 서버 설치 없이 실행할 수 있다.
- **Starter 의존성:** 관련 라이브러리를 묶어서 편리하게 사용할 수 있도록 제공한다.
- **실행 편의성:** 실행 가능한 JAR 파일을 생성하여 애플리케이션을 실행할 수 있다.

Spring Framework가 개발에 필요한 핵심 기능을 제공한다면, Spring Boot는 이러한 기능을 간편하게 설정하고 실행하도록 돕는다.

---

## 2. 프로젝트 환경 설정

### 프로젝트 구성

Spring Initializr를 이용해 Spring Boot 프로젝트를 생성했다.

| 항목 | 설정 |
|---|---|
| Language | Java |
| Java | 21 |
| Spring Boot | 4.1.2 |
| Build Tool | Gradle - Groovy |
| Packaging | Jar |
| 주요 의존성 | Spring Web MVC, Thymeleaf |

### 주요 디렉터리와 파일

| 위치 | 역할 |
|---|---|
| `src/main/java` | 애플리케이션의 Java 코드 |
| `src/main/resources/static` | 정적 콘텐츠 |
| `src/main/resources/templates` | Thymeleaf 화면 템플릿 |
| `src/main/resources/application.properties` | 애플리케이션 환경 설정 |
| `src/test/java` | 테스트 코드 |
| `build.gradle` | 의존성 및 빌드 설정 |
| `settings.gradle` | Gradle 프로젝트 이름 |

`build.gradle`은 프로젝트에서 사용할 라이브러리와 빌드 환경을 관리하고, `application.properties`는 서버 포트나 데이터베이스 연결 정보 등 애플리케이션 실행에 필요한 설정을 관리한다.

### 애플리케이션 실행

```java
@SpringBootApplication
public class HelloSpringApplication {

    public static void main(String[] args) {
        SpringApplication.run(HelloSpringApplication.class, args);
    }
}
```

- `@SpringBootApplication`: Spring Boot의 자동 설정과 컴포넌트 스캔 등의 기능을 활성화한다.
- `SpringApplication.run()`: Spring 애플리케이션과 Spring 컨테이너를 시작한다.

Spring Boot가 실행되면 내장 Tomcat 웹 서버가 시작되며, 기본적으로 `8080` 포트에서 HTTP 요청을 받을 수 있다.

### Gradle 빌드 및 JAR 실행

Windows에서는 다음 명령어로 프로젝트를 빌드할 수 있다.

```powershell
.\gradlew.bat build
```

빌드 과정에서는 컴파일과 테스트 등이 수행되며, 실행 가능한 JAR 파일이 생성된다.

```powershell
cd build\libs
java -jar hello-spring-0.0.1-SNAPSHOT.jar
```

JAR 파일 이름은 실제 빌드 결과에 따라 달라질 수 있다.

이를 이용하면 IntelliJ의 실행 기능을 사용하지 않고도 Spring Boot 애플리케이션을 실행할 수 있다.

---

## 3. Spring 웹 개발의 세 가지 방식

Spring Boot에서 웹 요청을 처리하는 대표적인 방식으로 **정적 콘텐츠, MVC와 템플릿 엔진, API**가 있다.

| 방식 | 처리 방법 | 응답 |
|---|---|---|
| 정적 콘텐츠 | 정적 파일을 그대로 제공 | HTML 등 파일 내용 |
| MVC + 템플릿 엔진 | Controller가 데이터를 전달하고 View를 생성 | HTML |
| API | Controller의 반환값을 HTTP 응답 본문으로 전달 | 문자열, JSON 등 |

### 3.1. 정적 콘텐츠

정적 콘텐츠는 서버에서 별도의 데이터 처리 없이 파일을 그대로 클라이언트에 전달하는 방식이다.

Spring Boot는 기본적으로 `src/main/resources/static` 디렉터리의 정적 파일을 제공할 수 있다.

예를 들어 다음 파일이 존재한다면

```text
src/main/resources/static/hello-static.html
```

아래 주소로 접근할 수 있다.

```text
http://localhost:8080/hello-static.html
```

별도의 Controller 매핑이 없다면 Spring MVC의 정적 리소스 처리 기능이 해당 파일을 찾아 응답으로 전달한다.

### 3.2. MVC와 템플릿 엔진

MVC는 **Model, View, Controller**의 약자이다.

| 구성 요소 | 역할 |
|---|---|
| Model | View에 필요한 데이터를 전달 |
| View | 사용자에게 보여줄 화면 생성 |
| Controller | HTTP 요청을 받아 처리 흐름을 제어 |

Spring MVC에서는 Controller가 요청을 처리하고 Model에 데이터를 저장한 후 View를 반환할 수 있다.

**Controller 예제**

```java
@Controller
public class HelloController {

    @GetMapping("hello-mvc")
    public String helloMvc(
            @RequestParam("name") String name,
            Model model) {

        model.addAttribute("name", name);
        return "hello-template";
    }
}
```

다음 주소로 요청한다고 가정한다.

```text
http://localhost:8080/hello-mvc?name=spring
```

**실행 과정**

1. `@GetMapping("hello-mvc")`에 의해 `helloMvc()`가 호출된다.
2. `@RequestParam("name")`이 URL의 `name` 파라미터를 전달받는다.
3. `model.addAttribute("name", name)`으로 View에 전달할 데이터를 저장한다.
4. `return "hello-template"`으로 View의 이름을 반환한다.
5. ViewResolver와 Thymeleaf가 `hello-template.html`을 이용해 HTML 응답을 생성한다.

주요 코드의 역할은 다음과 같다.

```java
@GetMapping("hello-mvc")
```

GET 요청을 특정 Controller 메서드에 연결한다.

```java
@RequestParam("name") String name
```

요청 파라미터에서 `name` 값을 추출한다.

```java
model.addAttribute("name", name);
```

View에서 사용할 데이터를 Model에 추가한다.

```java
return "hello-template";
```

문자열 자체를 응답으로 반환하는 것이 아니라, 사용할 View의 논리적인 이름을 반환한다.

일반적인 Thymeleaf 설정에서는 `templates/hello-template.html` 파일을 찾아 처리한다.

### 3.3. API와 @ResponseBody

API 방식에서는 HTML 화면 대신 데이터 자체를 HTTP 응답으로 전달할 수 있다.

Spring MVC에서 `@ResponseBody`를 사용하면 Controller의 반환값을 HTTP 응답 본문에 작성하도록 처리한다.

#### 문자열 반환

```java
@GetMapping("hello-string")
@ResponseBody
public String helloString(@RequestParam("name") String name) {
    return "hello " + name;
}
```

요청:

```text
http://localhost:8080/hello-string?name=spring
```

응답:

```text
hello spring
```

`@ResponseBody`가 있으므로 반환값을 View 이름으로 해석하지 않고 HTTP 응답 본문으로 전달한다.

#### Java 객체 반환

```java
@GetMapping("hello-api")
@ResponseBody
public Hello helloApi(@RequestParam("name") String name) {
    Hello hello = new Hello();
    hello.setName(name);
    return hello;
}
```

`Hello` 객체에 `name` 필드와 Getter가 정의되어 있다면 일반적인 Spring Boot 환경에서 JSON으로 변환할 수 있다.

요청:

```text
http://localhost:8080/hello-api?name=spring
```

JSON 응답:

```json
{
  "name": "spring"
}
```

JSON은 데이터를 표현하고 전달하기 위한 형식으로, 객체의 속성을 Key와 Value 형태로 나타낼 수 있다.

Spring Boot에서는 Jackson 등의 라이브러리를 통해 Java 객체를 JSON으로 변환한다.

---

## 4. HttpMessageConverter

`HttpMessageConverter`는 HTTP 요청과 응답에서 데이터를 변환하는 역할을 한다.

`@ResponseBody`로 반환값을 처리할 때는 일반적인 ViewResolver 대신 적절한 `HttpMessageConverter`가 사용된다.

대표적인 변환기는 다음과 같다.

| 변환기 | 역할 |
|---|---|
| `StringHttpMessageConverter` | 문자열을 HTTP 응답 본문에 작성 |
| Jackson 기반 JSON 변환기 | Java 객체를 JSON으로 변환 |

어떤 변환기를 사용할지는 반환 타입과 요청·응답의 미디어 타입 등을 고려해 결정된다.

### MVC와 @ResponseBody 처리 흐름

**MVC + 템플릿 엔진**

```text
HTTP 요청
   ↓
Controller
   ↓
Model + View 이름
   ↓
ViewResolver
   ↓
Thymeleaf
   ↓
HTML 응답
```

**API + @ResponseBody**

```text
HTTP 요청
   ↓
Controller
   ↓
Java 객체 또는 문자열
   ↓
HttpMessageConverter
   ↓
JSON 또는 문자열 응답
```

두 방식의 핵심적인 차이는 **Controller의 반환값을 View 이름으로 처리하는지, HTTP 응답 본문으로 처리하는지**에 있다.

---

## 5. 핵심 정리

- **Spring Framework**는 객체 관리, 의존성 주입, 웹 개발 등 애플리케이션 개발에 필요한 기능을 제공한다.
- **Spring Boot**는 자동 설정, Starter 의존성, 내장 웹 서버 등을 통해 Spring 애플리케이션의 설정과 실행을 간편하게 만든다.
- **Gradle**은 프로젝트의 의존성과 빌드를 관리하며, Spring Boot 애플리케이션을 실행 가능한 JAR 파일로 생성할 수 있다.
- **정적 콘텐츠**는 별도의 Controller 처리 없이 파일을 그대로 제공할 수 있다.
- **MVC 방식**은 Controller가 Model에 데이터를 저장하고 View를 통해 HTML을 생성한다.
- **`@GetMapping`**은 GET 요청을 메서드에 연결하고, **`@RequestParam`**은 요청 파라미터를 전달받는다.
- **`@ResponseBody`**를 사용하면 View를 거치지 않고 HTTP 응답 본문에 데이터를 전달한다.
- **`HttpMessageConverter`**는 문자열이나 Java 객체를 HTTP 응답에 적합한 형식으로 변환한다.
- Java 객체는 일반적인 Spring Boot 웹 환경에서 **JSON 형식으로 변환하여 반환**할 수 있다.
- MVC와 API 방식의 차이는 **화면을 생성해 반환하는지, 데이터를 응답 본문으로 전달하는지**에 있다.