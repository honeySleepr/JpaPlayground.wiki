OAuth 로그인 시 access token을 요청 할 때 필요한 데이터들을 DTO에 담아서 보내는 방법을 사용하였는데, 
유독 네이버에서만 401 에러가 발생하였다.(Github, Google은 정상 작동)

하지만 DTO 대신 `MultiValueMap`에 담아서 보내면 정상적으로 동작하였다.

- DTO와 MultiValueMap으로 보냈을 때의 RequestBody 차이는 다음과 같다
    - **DTO : <key, value>**
        
      ![image](https://user-images.githubusercontent.com/92678400/199007081-6269abb5-9796-4ff7-944f-6b569745cbb5.png)
        
    - **MultiValueMap : <key, ArrayList>**
        
      ![image](https://user-images.githubusercontent.com/92678400/199007118-77053625-e34c-41a8-9114-4448fdf18ec1.png)
        
    JSON으로 풀어 보면 다음과 각각 다음과 같이 된다고 한다
        
    ```json
      {"code":"123abc", "grant_type":"authorization_code"}
    ```
        
    ```json
      {"code":["123abc"], "grant_type":["authorization_code"]}
    ```
        
    - MultiValueMap은 하나의 Key 에 여러 Value가 담길 수 있는 형태이니 이해가 간다.  


즉 GitHub과 Google은 전자든 후자든 모두 파싱이 정상적으로 되도록 구현한 반면,

Naver는 후자의 형태로 구현되었을 때만 정상적으로 파싱이 되는 듯 하다.

결국 네이버에는 MultiValueMap으로 보내기 위해 다음과 같이 수동으로 만들어 주거나

```java
MultiValueMap<String, String> body = new LinkedMultiValueMap<>();
body.add(CODE, code);
body.add(CLIENT_ID, properties.getClientId());
body.add(CLIENT_SECRET, properties.getClientSecret());
body.add(GRANT_TYPE, properties.getGrantType());
```

DTO를 그대로 이용한다면 **ObjectMapper**를 이용해서 똑같이 구현할 수 있다

```java
MultiValueMap<String, String> requestBody = new LinkedMultiValueMap<>();
NaverAccessTokenRequest dto = new NaverAccessTokenRequest(code, properties);
requestBody.setAll(objectMapper.convertValue(dto, new TypeReference<>() {}));
```

결과적으로 현재 프로젝트에서는 GitHub과 Naver 로그인을 지원하도록 하였는데,
둘의 요청 방법을 통일 시키기 위해 GitHub도 MultiValueMap을 사용하는 방식으로 변경하였다.