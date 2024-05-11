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