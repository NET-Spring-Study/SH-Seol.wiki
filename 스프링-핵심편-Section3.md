Fix → Rate를 할 때 클라이언트인 OrderServiceImpl 코드를 고쳐야 한다.

```java
public class OrderServiceImpl implements OrderService {
// private final DiscountPolicy discountPolicy = new FixDiscountPolicy();
private final DiscountPolicy discountPolicy = new RateDiscountPolicy();
}
```

문제점!

- 우리는 역할과 구현을 충실하게 분리함
    - client(ServiceImpl)과 Interface(Policy)를 구분하였음
- 다형성도 활용하였고, 인터페이스와 구현 객체를 분리함
- OCP, DIP와 같은 SOLID원칙을 준수하였나?
    - **준수하지 못 함**
        - OCP: 변경 없이 확장할 수 있어야 하는데 Fix→Rate에서 client변경
        - DIP: client는 Interface에만 의존하는 것이 뿐만 아니라 그 아래에 구현 클래스에 의존

기대했던 의존관계

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/990ab0c4-e42c-4ccb-9f86-969e92718985/Untitled.png)

현실

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/edb65ea7-fbe9-44df-8962-021253064f49/Untitled.png)

문제 해결?

→ DIP를 위반하지 않도록 Interface에만 의존하도록 설계를 변경하자

```java
public class OrderServiceImpl implements OrderService {
//private final DiscountPolicy discountPolicy = new RateDiscountPolicy();
private DiscountPolicy discountPolicy;
}
```

구현체가 없는데?? 다른 누군가가 client에 policy의 구현 객체를 대신 생성하고 주입해야 한다. → **AppConfig**

### 관심사의 분리

배우는 본인의 역할에만 집중해야함. 상대 배역이 달라져도 같은 공연을 해야 함

→ 배우: client, 상대 배역: interface 내의 구현 객체

**AppConfig** → 별도의 공연 기획자

구현객체를 생성, 연결을 책임지는 별도의 설정 클래스

ctrl + b → 해당 위치로 가는 것

관심사의 분리 객체를 생성하고 연결 → AppConfig

```java
package hello.core;
import hello.core.discount.FixDiscountPolicy;
import hello.core.member.MemberService;
import hello.core.member.MemberServiceImpl;
import hello.core.member.MemoryMemberRepository;
import hello.core.order.OrderService;
import hello.core.order.OrderServiceImpl;

public class AppConfig {
	public MemberService memberService() {
		return new MemberServiceImpl(new MemoryMemberRepository());
	}
	public OrderService orderService() {
		return new OrderServiceImpl(
					new MemoryMemberRepository(),
					new FixDiscountPolicy());
	}
}
```

AppConfig는 실제 동작에 필요한 구현 객체를 생성

생성한 객체 인스턴스의 reference를 생성자를 통해 주입(DI)

ServiceImpl에 생성자를 만들고 config에서 주입.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/e895a66f-c076-476c-bb91-7ffedf9ff59f/Untitled.png)

→ Impl은 이제 실행에만 집중

SOLID 원칙

- SRP
    - 클라이언트 객체는 직접 구현 객체를 생성, 연결, 실행
    - 구현 객체를 생성 연결 → AppConfig, 클라이언트 → 실행만
- DIP
    - 기존에는 client가 interface 뿐만 아닌 policy에도 의존했지만, AppConfig가 policy객체 인스턴스를 클라이언트 코드 대신 생성하여 DI
- OCP
    - AppConfig가 의존관계를 Fix → Rate로 변경하기에 클라이언트 코드 변경 없음.
    - 소프트웨어 요소를 확장해도 사용 영역 변경은 닫혀 있음

IoC(Inversion of Control) : 제어의 역전

→ 내가 호출하는 게 아니라 framework가 호출하는 것

→ 프로그램의 제어 흐름을 직접 제어하는 것이 아니라 외부에서 관리하는 것

AppConfig가 등장 후 구현 객체는 자신의 로직만 실행, 제어 흐름은 AppConfig가 가져감

객체는 필요한 인터페이스 호출은 하지만 무엇이 실행될지는 모름

framework vs library

- 프레임워크는 내가 작성한 코드를 제어하고, 대신 실행 (JUnit)
    - life cycle속에서 framework이 있는데 필요한 것만 call-back식으로 불러지는 것
- 내가 작성한 코드가 직접 제어의 흐름을 담당하면 라이브러리
    - java 객체를 json으로 바꿀 때, 라이브러리를 불러서 직접 호출

의존관계 주입(DI)

- 정적인 클래스 의존관계
- 실행 시점에 결정되는 동적인 객체 의존 관계

1. 정직인 클래스 의존관계
    
    import 코드만 보고 의존관계를 쉽게 판단할 수 있다.
    
    application 실행 않고 tool을 통해 볼 수 있다
    
2. 동적인 객체 인스턴스 의존 관계
    
    app실행 시점에 외부에서 실제 구현 객체를 생성하고 클라이언트에 전달해서 실제 의존관계가 생기는 것
    
    참조값을 전달해서 연결
    
    클라이언트 코드 변경하지 않고 클라이언트가 호출하는 대상의 타입 인스턴스 변경 가능
    
    정적인 클래스 의존관계 변경하지 않고 동적인 객체 의존관계를 쉽게 변경 가능
    

IoC컨테이너, DI 컨테이너

- AppConfig처럼 객체를 생성하고 관리하면서 의존관계를 연결해 주는 것
→ IoC컨테이너 or DI 컨테이너
- DI에 초점을 맞추어 최근에는 주로 DI컨테이너라고 함
- 어샘블러, 오브젝트 팩토리 등으로 불리기도 한다.

스프링 컨테이너의 장점?

스프링 컨테이너가 대신 관리해주면서 더 큰 서비스를 만든다.