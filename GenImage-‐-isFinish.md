
<img width="300" alt="image" src="https://github.com/Eagle-Film/eagle-film-be/assets/30044929/6e330c4b-af0e-404b-a409-b2e2cda03d31">


현재 GPU가 **State2**이다. isFinish의 반환값이 True이면, **State3**로 전환한다.
* isFinish의 반환값이 False이면, 아직 infer 라우터의 요청이 처리 중이다.
* isFinish의 반환값이 True이면, 생성된 이미지를 반환받는다.




GPU 서버당 GPU 1대를 가정한다.


## Request
#### Request URL
```
GET http://[host]/v1/gen/isfinish?reqId=<request_id>
```

eg. requestId: 6655de7092800855756e3166

## Response
### Success
##### Status 200

### Resource Representation

```
{
  "finish": True,
  "image": ${Base64_encoded_image.png},
}
```

```
{
  "finish": False,
}
```


### Error
| HTTP Status | Code | Description |
|---|---|---|
| 500 | NOT_AVAILABLE | 기타 오류. 높은 확률로 서버 인스턴스 종료. |
