ApplicationContext는 스프링 컨테이너 이며 인터페이스

Spring Container를 생성할 때 구성 정보(AppConfig)를 넘기면

구성정보(AppConfig)에 대해 객체를 생성해줌

@Bean이 붙은 것은 모두 호출하고 Bean 이름으로 지정하고, return을 Bean 객체로 지정함

1. Bean 생성
- Bean 이름은 @Bean(name=””)를 통해 지정 가능
- but, 다른 이름을 부여해야 한다. 다른 bean이 무시, or 덮어씌워진다

기존에는 그냥 덮어씌워졌는데, 현재는 팅겨져버림

1. Bean DI 설정
- 의존관계가 자동으로 연결되는 경우가 있다.

Role ROLE_APPLICATION: 직접 등록한 애플리케이션 빈

Role ROLE_INFRASTRUCTURE: 스프링 내부에서 사용하는 빈

스프링 빈 조회

- 검증은 assertions로 한다!
    - Assertions할 때 alt + enter → on demand

```java
@Bean //이를 이용하면 스프링 컨테이너에 등록
    public MemberService memberService(){
        return new MemberServiceImpl(memberRepository());
    }
```

구체 타입 조회

```java
@Test
    @DisplayName("구체 타입으로 조회")
    void findBeanByName2(){
        MemberService memberService = ac.getBean( "memberService",MemberServiceImpl.class);
        assertThat(memberService).isInstanceOf(MemberServiceImpl.class);
    }
```

- 구체적인 타입을 적는 것은 좋지 않음
    - why? → 역할과 구현은 구분하고 역할에 의존해야 하기 때문

- Test를 만들 때는 실패 테스트도 만들어야 한다.

## 빈 조회 - 동일한 타입이 둘 이상

Test Code 내에서 따로 Configuration할 수 있다.

```java
@Configuration
    static class SameBeanConfig {

        @Bean
        public MemberRepository memberRepository1() {
            return new MemoryMemberRepository();
        }

        @Bean
        public MemberRepository memberRepository2() {
            return new MemoryMemberRepository();
        }
    }
```

type으로 조회할 때, type이 같은 것이 두개 이상 있으면 bean이름을 지정하여 찾을 수 있다.

```java
@Test
    @DisplayName("타입으로 조회시 같은 타임이 둘 이상 있으면, 빈 이름을 지정")
    void findBeanByName(){
        MemberRepository memberRepository = ac.getBean("memberRepository1", MemberRepository.class);
        assertThat(memberRepository).isInstanceOf(MemberRepository.class);
    }

    @Test
    @DisplayName("특정 타입 모두 조회하기")
    void findAllBeanByType(){
        Map<String, MemberRepository> beansOfType = ac.getBeansOfType(MemberRepository.class);
        for (String key : beansOfType.keySet()) {
            System.out.println("key = "+ key + " value = " + beansOfType.get(key));
            assertThat(beansOfType.size()).isEqualTo(2);
        }
    }
```

- 위 코드에 assertThat구문에서 isEqualTo(2)로 한 이유는 위에 선언된 빈이 2개이기 때문

## Spring Bean 조회 - 상속관계

- 부모타입으로 bean 조회 시, 자식들도 다 나오게 됨
- Object 조회

```java
@Test
    @DisplayName("부모 타입으로 모두 조회 - Object")
    void findAllBeanByObjectType(){
        Map<String, Object> beansOfType = ac.getBeansOfType(Object.class);
        for (String key : beansOfType.keySet()) {
            System.out.println("key = " + key + "value = " + beansOfType.get(key));

        }
    }
```

Java 객체는 모두 Object type이기 때문에 object로 조회 시에 기본으로 spring bean에 등록되어 있는 것들도 모두 나옴 

실제로는 Application Context에서 bean을 조회할 일이 거의 없음.

but, 가끔 순수한 java application에서 컨테이너를 생성해서 이런 일을 할 때가 있다.

또한 부모 타입으로 조회할 때 자식이 얼마나 나오는지 알아야 나중에 자동 의존관계 주입에서 문제 없이 할 수 있음

## BeanFactory, ApplicationContext

BeanFactory

- Spring Container 최상위 interface
- Bean 관리, 조회
- getBean() 제공

ApplicationContext

- BeanFactory 기능 모두 상속받음
- 부가기능 제공
    - MessageSource
    - EnvironmentCapable
    - ApplicationEventPublisher
    - ResourceLoader

**메시지소스를 활용한 국제화 기능**

- 한국에서 들어오면 한국어로, 영어권에서 들어오면 영어로 출력

**환경변수**

- 로컬, 개발, 운영등을 구분해서 처리

**애플리케이션 이벤트**

- 이벤트를 발행하고 구독하는 모델을 편리하게 지원

**편리한 리소스 조회**

- 파일, 클래스패스, 외부 등에서 리소스를 편리하게 조회

<aside>
💡 BeanFactory나 ApplicationContext를 스프링 컨테이너라 한다!

</aside>

## Java 코드, XML

Spring Container는 다양한 형식의 설정 정보 받아들일 수 있음

- Java, XML, Groovy
    - AppConfig를 Java 코드나 XML 뿐만 아니라
        
        또 다른 형식으로도 생성이 가능하다 
        

XML → 컴파일 없이 문서만 바뀌면 bean설정을 바꿀 수 있음

최근에는 xml로 잘 안한다

bean이랑 똑같이 1:1 mapping된다.

## Spring bean 설정 메타 정보 - BeanDefinition

- Spring Container는 Java인지 XML인지 몰라도 되고 BeanDefinition만 알면 된다.

BeanDefinition: 빈 설정 메타 정보

- @Bean, <bean> 당 각각 하나씩 메타 정보가 생성
- Spring은 이 정보를 기반으로 Spring bean생성

Bean Definition을 직접 생성할 수 있지만 실무에서는 거의 그럴 일 없다

```java
AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);

```

ApplicationContext로 하면 getBeanDefinition사용을 못한다

→ application을 사용하는 입장에서는 저런 것을 사용하지 않기에 정의되어 있지 않음

AppConfig를 통해 등록하는 것 → FactoryMethod를 통해 등록하는 방법