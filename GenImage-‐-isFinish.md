
<img width="300" alt="image" src="https://github.com/Eagle-Film/eagle-film-be/assets/30044929/6e330c4b-af0e-404b-a409-b2e2cda03d31">


현재 GPU가 **State2**, 혹은 **State3**이다
* State2 : isFinish의 반환값이 False이고, 아직 infer 라우터의 요청이 처리 중
* State3 : isFinish의 반환값이 True이고, infer 라우터의 요청이 마무리되어, 사진 반환을 대기 중

GPU 서버당 GPU 1대를 가정한다.


## Request
#### Request URL
```
GET http://[host]/v1/gen/isfinish
```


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
