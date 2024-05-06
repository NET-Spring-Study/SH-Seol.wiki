**Spring MVC란?**

Spring MVC란 웹 앱을 개발하기 위한 MVC 패턴 기반의 웹 프레임워크.

- Dispatcher Servlet: 클라이언트의 요청을 먼저 받아들이는 서블릿, 요청에 맞는 컨트롤러에 요청을 전달
- Handler Mapping: 해당 요청이 어떤 컨트롤러에게 온 요청인지 검사함
- Controller: 클라이언트의 요청을 받아 처리하여 결과를 디스패처 서블릿에게 전달
- ViewResolver: View의 이름을 통해 알맞은 View를 찾음
- View: 사용자에게 보여질 화면

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/5eae0a59-77c1-4ee4-9b1c-6db39fe7dfc0/Untitled.png)

과정

1. 클라이언트는 URL을 통해 요청을 전송
2. Dispatcher Servlet은 Handler Mapping을 통해 해당 요청이 어느 컨트롤러에게 온 요청인지 확인
3. Dispatcher Servlet이 Handler Adapter에게 요청의 전달을 맡김
4. Handler Adapter는 해당하는 Controller에게 요청을 전달
5. Controller는 비즈니스 로직을 처리한 후에 반환할 뷰의 이름을 반환
6. Dispatcher Servlet은 View Resolver를 통해 반환할 뷰를 찾음
7. Dispatcher Servlet은 Controller에서 View에 전달할 데이터를 추가
8. 데이터가 추가된 뷰를 반환

장점

- 의존성 주입(DI)을 통해 컴포넌트 간의 결합도를 낮출 수 있어 단위테스트가 용이함
- 제어의 역전(IoC)을 통해 빈(객체)의 라이프싸이클에 관여하지 않고 개발에 집중할 수 있음

단점

- XML을 기반으로 하는 프로젝트 설정은 너무 많은 시간을 필요로 함
- 톰캣과 같은 WAS를 별도로 설치해 주어야 함

해결책: Spring Boot

- AutoConfig로 복잡한 설정 자동화
- 자주 사용되는 라이브러리들의 버전 관리 자동화
- Tomcat과 같은 내장 웹서버 제공
- 실행 가능한 Jar로 개발 가능

일반적인 웹 앱 구조 

컨트롤러, 서비스, 리포지토리, DB, 도메인

컨트롤러 MVC의 컨트롤러

서비스: 비즈니스 로직 구현 (도메인 이용 동작)

리포지토리: DB접근, 도메인 객체를 DB에 저장하고 관리,

도메인: 비즈니스 도메인 객체, 주로 DB에 저장됨

회원 정보 저장은 interface로 저장(데이터 저장소 선정 안됐기 때문)

```java
public interface MemberRepository{
	Member save(Member member);
	Optional<Member> findById(Long id);
	List<Member> findAll();
}
//여기서 Optional은 null을 반환할 수 있음

public class MMR implements MemberRepository{
	private static Map<Long, Member> store = new HashMap<>();
}
//실무에서는 동시성 문제로 concurrent hashmap사용
```

메인을 실행하면서 테스트하기에는 너무 시간이 오래 걸려서 JUnit을 이용해 테스트 코드를 사용함

```java
package hello.hellospring.repository
//메인에서 필요한 부분을 가져옴

//@Test를 이용하여 test임을 나타냄

```

TDD: 테스트코드를 먼저 작성하고 틀에 맞춰 개발하는 것

Test가 끝날 때마다 repository를 지워주는 코드를 만들어야 함. → 콜백 메소드

```java
@AfterEach
public void afterEach() {
	repository.clearStore();
}

public void clearStore(){
	store.clear();
}

@Test
void 회원가입() {}

@BeforeEach

```

테스트는 의존관계가 없어야 하기에 한번 하면 저장소나 공용 데이터를 깨끗하게 지워야함.

테스트 코드는 한글을 써도 됨

given when then을 기반으로 만드는 것을 추천

@AfterEach는 테스트가 돌아간 후 돌아가는 것,

@BeforeEach는 테스트가 돌아가기 전 실행되는 것