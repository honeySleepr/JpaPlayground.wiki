현재 Controller 접근전에 처리할 로직은 2가지이다  
1. 첫 로그인 요청 시 각 OAuthServer로 Redirect 시켜주기
2. API 요청 시 권한을 가진 유저인지 검사하기

1번의 경우 {"/login/github", "/login/naver"} 에 대해서만 처리해주면 된다.  
2번의 경우 {"/login/**", "/refresh-token", "/*.ico", "/error", "/css/**"}를 **제.외.한 나머지 요청**에 대해서 처리해주어야 한다.

### Interceptor와 Filter 비교 
둘다 Bean으로 등록되며, Bean 주입도 가능하다

**인터셉터**

- 장점 : 인터셉터는 특정 uri들을 손쉽게 제외시킬 수 있는 `excludePathPatterns()` 메서드를 제공한다.  
- 단점 : 디스패처 서블릿 이후에 호출되기 때문에, 필터에 비해 거쳐야하는 로직이 많다

**필터**

- 장점 : 디스패처 서블릿 이전에 호출되기 때문에 인터셉터에 보다 빠르게 처리된다.(이 차이가 체감이 될 정도는 아닐 것 같지만, 수많은 요청을 처리하다보면 그 차이가 쌓이지 않을까)  
- 단점 : 특정 uri들을 손쉽게 제외시키는 메서드가 없다.  
✅ `OncePerRequestFilter`를 구현하면 `shouldNotFilter()` 메서드를 통해 uri들을 제외 시킬 수 있다.

<br>

> ~종합해 봤을 때, 필터의 단점은 Map과 `shouldNotFilter()`를 이용해 해결할 수 있을 것 같고, 인터셉터 보다 먼저 처리되는 장점도 있으니 **필터**로 통합하는게 좋을 것 같다~

### UPDATE

필터로 합치려고 했으나 귀찮은 점을 또 발견했다

- 필터에서 던진 에러는 `@ControlllerAdvice`가 못 잡기 때문에,   
Exception을 잡아서 `ExceptionHandler`로 전달하는 필터와 `@Configuration` 파일을 또 만들어줘야해서[(링크)](https://stackoverflow.com/a/55864206/17365237)
쓸데없이 복잡해진다

**그래서 다시 Filter와 Interceptor로 나누기로 하였다.**

