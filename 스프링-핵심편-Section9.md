## 빈 스코프란?

spring bean → singleton scope로 생성

스프링은 다양한 스코프 지원

- 싱글톤: 컨테이너 시작과 종료까지 유지
- 프로토타입: 빈의 생성과 의존관계 주입하고 초기화까지 해주고 끝. 종료메서드 x

**웹 관련 스코프**

- **request**: 웹 요청이 들어오고 나갈때 까지 유지되는 스코프
- **session**: 웹 세션이 생성되고 종료될 때 까지 유지되는 스코프(로그인)
- **application**: 웹의 서블릿 컨텍스트와 같은 범위로 유지되는 스코프

컴포넌트 스캔 자동 등록

```java
@Scope("prototype")
@Component
public class HelloBean {}
```

수동 등록

```java
@Scope("prototype")
@Bean
PrototypeBean HelloBean() {
	return new HelloBean();
}
```

## 프로토타입 스코프

**싱글톤 빈 요청**

1. 싱글톤 스코프의 빈을 스프링 컨테이너에 요청
2. 컨테이너는 본인이 관리하는 빈 반환
3. 컨테이너에 같은 요청 → 같은 객체 인스턴스의 스프링 빈 반환

**프로토타입 빈 요청**

1. 프로토타입 스코프의 빈을 스프링 컨테이너에 요청
2. 스프링 컨테이너는 요청 시점에 프로토타입 빈 생성, 필요한 의존관계 주입

**프로토타입 빈 요청2**

1. 스프링 컨테이너는 생성한 프로토타입 빈을 클라이언트에 반환
2. 스프링 컨테이너 이후 같은 요청에 항상 새로운 프로토타입 빈을 생성, 반환

**핵심**

스프링 컨테이너는 

- 프로토 타입 빈 생성
- 의존관계 주입
- 초기화까지만 처리

스프링 빈은 컨테이너 생성 시점에 초기화 메서드 실행, 프로토 타입은 빈을 조회할 때 생성, DI, 초기화 메서드까지만 관여하고 더는 관리하지 않음.

따라서 스프링 컨테이너가 종료될 때 @PreDestroy가 실행되지 않음

프로토타입 빈 특징

- 스프링 컨테이너에 요청할 때 마다 새로 생성
- 컨테이너는 프로토타입 빈의 생성, DI, 초기화 까지만 관여
- 종료 메서드 호출되지 않음
- 프로토타입 빈은 빈을 조회한 클라이언트가 관리. 종료 메서드 호출도 클라이언트가 직접

## 프로토타입 스코프 - 싱글톤 빈과 함께 사용시 문제점

싱글톤 빈과 함께 사용할 때는 의도한 대로 잘 동작하지 않음

### 프로토타입 빈 직접 요청

클라이언트a,b가 각각 스프링 컨테이너에 프로토타입 빈을 요청하고 각 경우에 count가 진행되었을 때, count는 1,1

### 싱글톤 빈에서 프로토타입 빈 사용

클라이언트 a,b가 싱글톤인 clientBean에 logic()을 호출하면

prototypeBean의 함수를 호출하여 count 증가시키는데,

a이후 b가 요청을 해도 같은 clientBean이 반환, prototypeBean은 이미 과거에 주입이 끝난 bean. 

사용할 때마다 새로 생성되는 것이 아님.

⇒ count = 2

프로토타입 빈은 싱글톤 빈이 끝날 때 까지 유지됨

## 프로토 타입 스코프 - 싱글톤 빈과 함께 사용시 Provider로 문제 해결

싱글톤 빈과 프로토타입 빈을 함께 사용할 때, 항상 새로운 프로토타입 빈을 생성하는 방법?

### 스프링 컨테이너에 요청

- 가장 간단한 방법
- 의존관계를 외부에서 주입(DI)가 아니라, 직접 필요한 의존관계를 찾음(DL Dependency Lookup 의존관계 탐색)
- spring의 애플리케이션 컨텍스트 전체를 주입받으면 컨테이너에 종속, 단위테스트 어려워짐

### ObjectFactory, ObjectProvider

ObjectProvider → 딱 필요한 DL 서비스 제공

- getObject() → 컨테이너를 통해 해당 빈 찾아 반환(DL)

특징

- ObjectFactory: 기능이 단순, 별도의 라이브러리 x, 스프링에 의존
- ObjectProvider: 편의 기능 많고 별도의 라이브러리 필요x, 스프링에 의존

### JSR-330 Provider

- provider.get()으로 새로운 프로토타입 빈 생성
- get()호출시 스프링 컨테이너를 통해 해당 빈 반환(DL)
- 자바 표준
- 딱 필요한 정도의 DL기능 제공
- 별도의 라이브러리 필요
- 다른 컨테이너에서도 사용 가능

## 웹 스코프

- 웹 환경에서만 동작
- 스프링이 해당 스코프 종료시점까지 관리→ 종료 메서드 호출됨

종류

- request: HTTP 요청 하나가 들어오고 나갈 때 까지 유지되는 scope
- session: HTTP Session과 동일한 생명주기
- application: ServletContext와 동일한 생명주기
- websocket: websocket과 동일한 생명주기

## request 스코프 예제

동시에 여러 HTTP 요청이 오면 어떤 요청이 남긴 로그인지 구분하기 어려움

→ request 스코프

```java
[d06b992f...] request scope bean create
[d06b992f...][http://localhost:8080/log-demo] controller test
[d06b992f...][http://localhost:8080/log-demo] service id = testId
[d06b992f...] request scope bean close
```

기대하는 공통 포멧: [UUID][requestURL] {message}

- UUID를 통해 HTTP 요청 구분하자. (UUID는 겹치지 않을 것. 확률 극악)
- requestURL로 어떤 URL요청에 남은 로그인지 확인하자.

→ 스프링 애플리케이션 실행 시점에서 싱글톤 빈은 생성해서 주입 가능, request bean은 아직 생성되지 않음. 요청이 들어와야 생성 가능

문제를 어떻게 해결할까?

## 스코프와 provider

1. Provider 사용

- ObjectProvider 덕에 ObjectProvider.getObject() 호출 시점까지 request scope 빈 생성을 지연
- ObjectProvider.getObject()를 호출하는 시점에 http 요청이 진행 중, request scope 빈의 생성이 정상 처리
- ObjectProvider.getObject()를 LogDemoController, LogDemoService` 에서 각각 한번씩 따로 호출해도 같은 HTTP 요청이면 같은 스프링 빈이 반환된다

## 스코프와 프록시

1. Proxy  사용

```java
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class MyLogger {
}
```

- 적용 대상이 interface → INTERFACES, 클래스면 TARGET_CLASS

### 웹 스코프와 프록시 동작 원리

CGLIB 라이브러리로 클래스를 상속받은 **가짜 프록시 객체**를 만들어서 주입.

가짜 프록시 객체는 요청이 오면 내부에서 진짜 bean을 요청하는 로직이 존재함

- 가짜 프록시 객체는 원본 클래스를 상속 받아서 만들어짐. 클라이언트 입장에서는 원본인지 아닌지 모르게 동일하게 사용 가능(다형성)
- 가짜 프록시는 실제 request scope와는 관계가 없음. 내부에 위임 로직만 있고 singleton처럼 동작
- 핵심은 진짜 객체 조회를 필요한 시점까지 지연처리 한다는 점
- 애노테이션 설정 변경만으로 원본 객체를 프록시 객체(가짜)로 대체 → 다형성, DI 컨테이너의 강점

꼭 필요한 곳에만 최소화해서 사용하자..유지보수가 어렵다..