<details><summary> 에러 stack (펼치기)</summary><br>

```
Caused by: java.lang.NullPointerException: null
    at com.jpaplayground.global.oauth.OAuthPropertyHandler.getProperties(OAuthPropertyHandler.java:19) ~[classes/:na]
    at com.jpaplayground.global.oauth.GitHubService.<init>(GitHubService.java:35) ~[classes/:na]
    at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method) ~[na:na]
    at java.base/jdk.internal.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62) ~[na:na]
    at java.base/jdk.internal.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45) ~[na:na]
    at java.base/java.lang.reflect.Constructor.newInstance(Constructor.java:490) ~[na:na]
    at org.springframework.beans.BeanUtils.instantiateClass(BeanUtils.java:211) ~[spring-beans-5.3.22.jar:5.3.22]
    ... 91 common frames omitted
```

</details> 

- **문제의 코드(Option1)**

```java
public class GitHubService {

	private final OAuthProperties oAuthProperties;
	private final RestTemplate restTemplate;

	public GitHubService(OAuthPropertyHandler oAuthPropertyHandler, RestTemplate restTemplate) {
		this.oAuthProperties = oAuthPropertyHandler.getProperties(getOAuthServer()); <<-- 여기가 문제
		this.restTemplate = restTemplate;
	}
```

```java
@Getter
@ConstructorBinding
@RequiredArgsConstructor
@ConfigurationProperties(prefix = "oauth")
public class OAuthPropertyHandler {

   private final Map<OAuthServer, OAuthProperties> server;

   public OAuthProperties getProperties(OAuthServeroAuthServer) {
      return server.get(oAuthServer); <<--server가 null
   }

}
```

✅  test/resources/application.yml 에 config 파일을 import 해주어 해결하였다

```java
spring:
  config:
    import: oauth.yml
```

❗ 그런데 위 상황에서 test/../application.yml 을 수정하지 않아도 `GithubService`를 다음과 같이 수정하면 성공적으로 실행된다

- 수정한 코드(**Option2**)

```java
@Autowired
	public GitHubService(OAuthPropertyHandler oAuthPropertyHandler, RestTemplate restTemplate,
		MemberRepository memberRepository) {
		this.oAuthPropertyHandler = oAuthPropertyHandler;
		this.restTemplate = restTemplate;
		this.memberRepository = memberRepository;
	}

	public Member login(String code) {
		oAuthProperties = oAuthPropertyHandler.getProperties(getOAuthServer()); <<-- 초기화 로직을 여기로 이동
		...
```

**문제 상황을 종합적으로 정리하자면 **

- **Option1** 상황일 때는
    - `@WebMvcTest` 실패 (단, `@EnableConfigurationProperties(OAuthPropertyHandler.class)`을 붙여주면 **성공**)
    - `@SpringBootTest` 실패

- **Option2** 상황일 때는
    - `@WebMvcTest` 실패 (단, `@EnableConfigurationProperties(OAuthPropertyHandler.class)`을 붙여주면 **성공**)
    - `@SpringBootTest` **성공**

- test/..application.yml 수정 시
    - `@WebMvcTest` 실패 (단, `@EnableConfigurationProperties(OAuthPropertyHandler.class)`을 붙여주면 **성공**)
    - `@SpringBootTest` **성공**
    

**원인 분석**

- WebMvcTest는 **지정된 Controller Bean**과, **Web 계층 Bean만** 가져온다. 여기서 OAuthPropertyHandler는 Web 계층에 속한 Filter에 주입 되는 Bean이었기 때문에 `EnableConfigurationProperties`를 이용해 따로 넣어주지 않으면 에러가 나던 것
    
    ( 에러 또한 NPE가 아니라 애플리케이션 시작 단계에서 실패 : `APPLICATION FAILED TO START`) 
    
- **SpringBootTest**는 모든 Bean을 로딩한다
    - 우선 적용되는(이 경우 test 디렉토리에 있는) application.yml 파일에 설정된 Configuration 파일을 찾아서 환경 설정을 먼저 실행합니다
        1. 이때 경우가 나뉘는데, test 설정파일과 main의 설정파일이 이름이 default로 같으면(=`application.yml`) 이 둘을 한꺼번에 사용하지 못하고 우선순위 높은 application.yml로 먼저 환경 설정을 마친 뒤, 부족한 설정 파일이 있다면 다음 application.yml파일을 불러오는 것으로 보인다

        2. 애초에 test의 설정파일 이름이 main의 default 설정파일과 이름이 다르다면(ex: `application-test` & `application`) 둘을 동시에 불러와서 환경 설정을 한다!
            - 물론 이 경우 @ActiveProfiles를 이용해 application-test를 사용하도록 지정해야하고, 항상 default application.yml을 같이 불러오는 것이 아니라 지금 처럼 test에서 필요한 설정파일을 못 찾은 경우에만 같이 불러오는 것 같다

이렇게 되면 GitHubService의 생성자에서는 null이 떴지만 나중에 호출 되는 메서드에서는 값이 제대로 매핑된 것이 설명이 된다