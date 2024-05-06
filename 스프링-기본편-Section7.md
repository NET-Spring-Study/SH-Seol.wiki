AOP

모든 메소드의 호출 시간을 측정하고 싶으면?

핵심은 비즈니스 로직임, 핵심 관심 사항. 시간은 공통 관심 사항.

시간 측정하고 싶다고 모든 로직을 찾아가면서 변경하는건 어려움.

그래서 사용하는 것이 AOP

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/c71b1717-9300-4f68-a295-7c5d5dec6dbd/2bf0fe1c-2faa-420b-81df-1f475307d53f/Untitled.png)

시간 측정 AOP를 가운데에 구축

AOP를 스프링 빈에 등록 후 적용을 하면

memberService 호출할 때 프록시를 통해 이를 복제한 후 동작함. 동작이 끝난 후에 실제에 적용

→ 프록시 방식의 AOP