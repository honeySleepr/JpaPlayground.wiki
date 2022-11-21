
## 문제

공통 Response 클래스 하나로 다음과 같은 응답 형태를 만들고 싶었다   
- List일 때는 `data:[{},{}..]`
- 단건 데이터일 때는 `data:{}`


<details><summary>JSON 응답 예시(펼치기)</summary><br>

- List 응답
```json
{
  "paging": {
    "size": 10,
    "page": 0,
    "last": false,
    "numberOfElements": 10,
    "sort": []
  },
  "data": [
    {
      "id": 1,
      "name": "파이프라인 펀치",
      "price": 2200,
      "sellerId": 1,
      "reserved": false
    },
    {
      "id": 2,
      "name": "울트라",
      "price": 2200,
      "sellerId": 1,
      "reserved": false
    },
    ...
  ]
}

```

- 단건 응답

```json
{
  "paging": null,
  "data": {
    "id": 14,
    "name": "감귤 한 박스",
    "price": 10000,
    "sellerId": 1,
    "reserved": false
  }
}
```

</details> 

## 시도 및 실패 

제네릭을 이용해 구현해보려했으나, 하나의 클래스 내에서 하나의 필드(data)를 두고
- **단건 데이터는 `T` 타입**으로, 
- **List 데이터는 `List<T>` 타입**으로  

분리할 방법을 찾지 못했다.

## 대안

- 응답 객체를 두 개의 클래스로 분리하거나(단건 데이터 용, List 용)
- 아래와 같이 단건 데이터일 때도 List로 받는다.

```java
public class CommonResponseDto<T> {

	private final Paging paging;
	private final List<T> data = new ArrayList<>();

	public PagingResponseDto(Slice<T> slice) {
		this.paging = new Paging(slice);
		this.data.addAll(slice.getContent());
	}

	public PagingResponseDto(T singleBody) {
		this.paging = null;
		this.data.add(singleBody);
	}
}
```

```java
public class CommonResponse<T> extends ResponseEntity<CommonResponseDto<T>> {

	public CommonResponse(Slice<T> body) {
		super(new CommonResponseDto<>(body), null, HttpStatus.OK);
	}

	public CommonResponse(T body) {
		super(new CommonResponseDto<>(body), null, HttpStatus.OK);
	}
}
```

## 결과/결론

절충안으로 List 데이터일 때만 custom 응답 객체인 `PagingResponse`, `PagingResponseDto`를 사용하고,  
단건일 때는 그냥 `ResponseEntity`를 사용하기로 하였다. 그 이유는 다음과 같다.

1. 공통 응답 형식을 만들겠다는 이유 때문에 쓰지도 않는 `page` 필드를 단건 데이터일 때도 포함시키는 것은 적절하지 않다는 생각이 들었다.
2. 프론트엔드 지인한테 물어보니 단건 데이터 응답인 경우 배열이나 계층 형태 보다는 그냥 (data 필드 없이) 오브젝트 형태 그대로 내려주는 게 더 처리하기 편하다는 피드백을 받았다.

 