스프링 빈과 의존 관계

컨트롤러가 멤버 서비스를 이용해서 데이터 조회 등을 해야함 → 의존관계에 있음

이 때 컨트롤러는 Service에 의존을 함.

```java
@Controller
public class MemberController{
	private final MemberService memberService;
	
	@Autowired
	public MemberController(MemberService memberService){
		this.memberService = memberService;
	}
}
```

생성자에 @Autowired가 있으면 코드에서 멤버서비스를 스프링이 스프링 컨테이너에 있는 멤버서비스와 연결함. 의존성 주입

이 때 MemberService에 @Service가 붙어 있지 않으면 Spring이 순수한 자바코드로 인식해서 자기가 관리를 안하는 것으로 알아버림. 따라서 붙여야 함. Repository도 마찬가지

Controller로 외부 요청 받고 Service에서 비즈니스 로직을 만들고 Repository에 저장하는 것은 정형화 되어 있음

스프링 빈 등록 2가지 방법

컴포넌트 스캔과 자동 의존 관계 설정

1. @Controller … 이건 컴포넌트 스캔과 자동 의존 관계 설정
2. 자바 코드로 직접 스프링 빈 등록하기

기본으로 싱글톤 등록 (멤버 서비스는 멤버 서비스 하나만) 메모리 절약을 위해

1. 컴포넌트 스캔 원리

@Component가 있으면 스프링 빈으로 자동 등록됨, @Controller, Service, Repository는 안에 @Component가 있어서 자동 등록 됨

1. 직접 스프링 빈 등록
    
    class 위에 @Configuration을 해 놓고
    
    그 안에 등록하고 싶은 것 위에 @Bean
    

DI에는 필드 주입, setter 주입, 생성자 주입 이렇게 3가지가 있음.

setter위에 Autowired하는 것이 setter주입 → public하게 둬야하는데 중간에 바뀌면 문제 생길 수 있음.

대부분 생성자 주입을 권장함

실무에서는 컴포넌트 스캔을 주로 사용함. 상황에 따라 설정을 통해 스프링 빈으로 주입함.

@Autowired는 스프링 빈이 관리하는 객체에만 적용이 됨

**Servlet(서블릿)이란?**

→ 클라이언트의 요청을 처리, 결과를 반환하는 servlet클래스의 구현 규칙을 지킨 자바 웹 프로그래밍 기술

Spring MVC에서 Controller로 이용. 사용자의 요청을 받아 처리한 후에 결과를 반환