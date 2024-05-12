## 컴포넌트 스캔과 의존관계 자동 주입

- 지금까지 Spring bean을 등록할 때 @Bean이나 XML에서는 <bean>을 사용하였다.
- 실무에서는 bean이 수십, 수백개가 되기에 귀찮아진다.
- spring은 자동으로 bean을 등록하는 컴포넌트 스캔 기능을 제공
- 의존관계 자동 주입해주는 @Autowired 기능도 제공

```java
@ComponentScan(
excludeFilters = @Filter(type = FilterType.ANNOTATION, classes =
Configuration.class))
```

여기서 설정한 정보들은 ComponentScan 대상에서 제외

컴포넌트 스캔은 이름 그대로 `@Component` 애노테이션이 붙은 클래스를 스캔해서 스프링 빈으로 등록한다.

@Autowired는 자동으로 DI

### @ComponentScan

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/4447d396-d8ce-468c-bb95-2f52e0984ea8/Untitled.png)

- @ComponentScan 은 @Component가 붙은 모든 클래스를 Spring Bean으로 등록
- Spring Bean의 기본 이름은 클래스명을 사용하되 맨 앞글자만 소문자
    - MemberServiceImpl → memberServiceImpl
    - 빈 이름 직접 지정하고 싶다? → @Component(”memberService2)

### @Autowired

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/c6a26e14-0683-46e6-97b7-4ee126095820/Untitled.png)

- 생성자에 @Autowired 지정하면 Spring Container가 자동으로 해당 Spring bean을 찾아서 주입
- 기본 조회 전략은 타입이 같은 빈을 찾아서 주입
    - getBean(MemberRepository.class)와 동일

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/b2d576ac-0842-4aa6-b0ca-0e877d802f2f/Untitled.png)

- 생성자에 파라미터가 많아도 다 자동 주입

## 탐색 위치와 기본 스캔 대상

### 탐색할 패키지의 시작 위치 지정

```java
@ComponentScan(
        basePackages = "hello.core.member",
        basePackageClasses = AutoAppConfig.class,
        excludeFilters = @ComponentScan.Filter(type = FilterType.ANNOTATION, classes = Configuration.class)
)
```

- basePackages 에 지정된 위치부터 ComponentScan을 한다.
- 사용하는 이유는 시간 절약!
- basePackages = {"hello.core", "hello.service"} 여러 시작 위치 지정 가능
- basePackageClasses는 지정한 클래스의 패키지를 탐색 시작 위치로 지정
- 지정하지 않은 default 상태는 @ComponentScan이 붙은 설정 정보 클래스의 패키지가 시작 위치

**권장 방법**

패키지 위치를 지정하지 않고, 설정 정보 클래스의 위치(@ComponentScan이 붙은 곳)를 최상단에 두는 것.

 

스프링 부트를 사용하면 @SpringBootApplication 를 프로젝트 시작 루트 위치에 두는 것이 관례

### 컴포넌트 스캔 기본 대상

- @Component: 컴포넌트 스캔
- @Controller: Spring MVC 컨트롤러
- @Service: 비즈니스 로직
- @Repository: 스프링 데이터 접근 계층
- @Configuration: 스프링 설정 정보

> Annotation에 상속관계는 없다. Annotation이 특정 annotation을 들고 있는 것을 인식할 수 있는 것은 Java가 아닌 Spring이 지원하는 기능
> 

컴포넌트 스캔 용도 뿐만 아니라 부가 기능을 수행하는 것

- @Controller: spring MVC controller로 인식
- @Repository: spring 데이터 접근 계층으로 인식, 데이터 계층의 예외를 스프링 예외로 변환
- @Configuration: 스프링 설정 정보로 인식, 싱글톤을 유지하도록 추가 처리
- @Service: 개발자들이 비즈니스 로직(계층)을 인식하는 데 도움이 됨

## 필터

```java
@ComponentScan(
            includeFilters = @Filter(type = FilterType.ANNOTATION, classes = MyIncludeComponent.class),
            excludeFilters = @Filter(type = FilterType.ANNOTATION, classes = MyExcludeComponent.class)
    )
```

- 여기서 type에 들어간 것은 기본 값이기에 빼도 됨
- includeFilters에 MyIncludeComponent annotation을 추가해서 BanA가 스프링 빈에 등록
- excludeFilters에 MyExcludeComponent를 추가해서 BeanB는 등록되지 않음

### FilterType 옵션

- ANNOTATION: 기본값, 애노테이션을 인식해서 동작한다.
ex) `org.example.SomeAnnotation`
- ASSIGNABLE_TYPE: 지정한 타입과 자식 타입을 인식해서 동작한다.
ex) `org.example.SomeClass`
- ASPECTJ: AspectJ 패턴 사용
ex) `org.example..*Service+`
- REGEX: 정규 표현식
ex) `org\\.example\\.Default.*`
- CUSTOM: `TypeFilter` 이라는 인터페이스를 구현해서 처리
ex) `org.example.MyTypeFilter`

BeanA도 빼고 싶다면

```java
@ComponentScan(
includeFilters = {
@Filter(type = FilterType.ANNOTATION, classes =
MyIncludeComponent.class),
},
excludeFilters = {
@Filter(type = FilterType.ANNOTATION, classes =
MyExcludeComponent.class),
@Filter(type = FilterType.ASSIGNABLE_TYPE, classes = BeanA.class)
}
)
```

includeFilters를 사용할 일은 거의 없다. excludeFilters를 사용하는 일도 많지는 않다.

## 중복 등록과 충돌

1. 자동 빈 등록 vs 자동 빈 등록
2. 수동 빈 등록 vs 자동 빈 등록

### 1. 자동 빈 등록 vs 자동 빈 등록

- 컴포넌트 스캔에 의해 자동으로 스프링 빈이 등록되는데, 그 이름이 같은 경우 스프링은 오류를 발생시킨다.
    - `ConflictingBeanDefinitionException` 예외 발생

### 2. 수동 빈 등록 vs 자동 빈 등록

- 이 경우 수동 빈 등록이 우선권을 가진다.

**수동 빈 등록시 남는 로그**

```
Overriding bean definition for bean 'memoryMemberRepository' with a 
different definition: replacing
```

하지만 이러한 경우는 대부분 여러 설정들이 꼬여서 이런 결과가 만들어진다.

→ **정말 잡기 어려운 버그가 만들어진다**

⇒ 최근 스프링 부트는 수동 빈 등록과 자동 빈 등록이 충돌나면 오류가 나도록 기본 값을 바꾸었다.

**수동 빈 등록, 자동 빈 등록 오류시 스프링 부트 에러**