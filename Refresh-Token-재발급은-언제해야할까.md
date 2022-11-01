### 문제
- 현재 RefreshToken 수명은 2주로 잡아놨다. 

- 하지만 Refresh Token 재발급 로직이 없기 때문에, 2주 후에는 다시 로그인을 해야한다.
- 즉, 13일 째 날 까지도 꾸준히 앱을 사용했더라도, 2주째인 다음날이 되면 로그인을 다시 해야 하는 것이다.

비록 API 서버이긴 하지만, 실제 앱/웹을 만든다면 사용자 입장에서는 어처구니가 없을 것 같다.

---
### 해결 방안
이러한 불편함을 개선하기 위한 두 가지 방법을 생각해보았다.
1. Refresh Token이 만료된 상태로 Access Token 재발급 요청을 하는 경우, Refresh Token도 재발급해 준다
2. Access Token 재발급 요청 시 Refresh Token도 매번 재발급한다(Refresh Token Rotation)

**1번 방법은**  
- Redis에 저장된 Refresh Token 수명이 2주이기 때문에 어차피 인증이 실패하게 된다.

- 그렇지 않다고 하더라도, 사용자가 아무리 오랫동안 앱을 이용하지 않아도 이전에 사용했던(만료된 지 한참 된) AccessToken과 Refresh Token을 같이 보내게 되면 토큰을 재발급해주는 것은 보안상 문제가 될 것 같다.
- 또한, 클라이언트는 AccessToken 재발급을 요청했는데, 어떤 경우에는 Access Token만 재발급 되고, 어떤 경우에는 Access Token과 Refresh Token이 둘 다 재발급되는 것 또한 이상하다.

**2번 방법은**  
- Token 재발급 시마다 기존에 저장된 Refresh Token을 갈아끼워야한다. 하지만 Redis에 저장하는 것이니 오버헤드가 크지 않을 것 같다.
- 1번 방법과 달리 Token 재발급에 대해 일관된 응답(둘다 재발급)을 내려줄 수 있다.

---
### 결론

> 2번 방법이 나을 것 같다 (Refresh Token Rotation)
