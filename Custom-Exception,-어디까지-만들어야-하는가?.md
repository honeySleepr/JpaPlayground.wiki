> 도메인 별, 에러 타입별 Exception을 따로따로 만들어야할까? (ex: ProductException, ProductNotFoundException)   
아니면 BusinessException 하나로 퉁치고 ErrorCode 만으로 에러들을 구별해도 될까?

 1. 어차피 BusinessException 하나만으로도 ErrorCode를 이용해 비즈니스 에러들을 구분 할 수 있지만,  
도메인별 Exception을 두는게 한 눈에 "어떤 도메인으로 인해 발생한 에러구나~"를 알 수 있어서 좋았다

2. 하지만 모든 경우의 도메인 에러를 따로 만든다면 (ex: ProductNotFoundException, ProductReservedException 등등)
코드가 너무 많아지고 유지보수성이 떨어진다고 느꼈다.

✅  그래서 절충안으로 BusinessException을 상속받는 도메인별 대표 에러만 만들고(ex: ProductException)
자세한 에러 내용은 ErrorCode를 이용해 처리하기로 하였다.