
<img width="300" alt="image" src="https://github.com/Eagle-Film/eagle-film-be/assets/30044929/6e330c4b-af0e-404b-a409-b2e2cda03d31">


현재 GPU가 **State1**이다. infer 라우터에 request를 요청하면 **State2**로 전환한다. **State2**는 이미지를 생성하는 상태이다.


GPU 서버당 GPU 1대를 가정한다.


## Request
#### Request URL
```
POST http://[host]/v1/gen/infer
```


## Response
### Success
##### Status 200

### Resource Representation

```
{
  "images": [Base64_encoded_image.png],
  "gender": int1,
  "reqId": str
}
```

gender: 0 - 남
gender: 1 - 여

reqid: request ID (eg. "6655de7092800855756e3166")


### Error
| HTTP Status | Code | Description |
|---|---|---|
| 500 | NOT_AVAILABLE | 알 수 없는 이유로, 요청 후 5초 이내에 서비스가 killed. |
| 503 | OCCUPIED | 이미 인스턴스 실행 중. |
