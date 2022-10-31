> RestTemplate으로 받은 Nested JSON 응답을 `Map<String, Object>` 형태로 받아 처리하는 방법

value를 object로 받는 이유는, 아래와 같은 nested json인 경우를 위해서이다

```json
{
  "resultcode": "00",
  "message": "success",
  "response": {
    "email": "openapi@naver.com",
    "nickname": "OpenAPI",
		...
  }
}
```
<br>
이 경우 우선 다음 방법으로 Map<String,Object>로 꺼낸다

```java
Map<String, Object> oAuthResponse = restTemplate.exchange(
properties.getUserInfoRequestUrl(), 
HttpMethod.GET, 
requestHttpEntity, 
new ParameterizedTypeReference<Map<String, Object>>() {}).getBody();
```
<br>
그 다음에 Value가 단일 값이라면 `(String)map.get("key")` 형태로 꺼내면 되고, 그렇지 않고 Nested 형태인 부분은 Object를 우선 꺼낸 다음에, `objectMapper`를 이용해서 Map<String,String>으로 다시 변환해서 사용하면 된다.

```java
Object response = oAuthResponse.get("response");

Map<String, String> userInfo = new HashMap<>(objectMapper.convertValue(response, new TypeReference<>() {}));
```