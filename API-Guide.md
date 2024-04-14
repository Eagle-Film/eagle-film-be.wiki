# Request
모든 요청은 JSON 응답만 지원한다. 즉, 모든 요청은 Request Header에 아래의 내용을 필요로 한다.
```
Accept : application/json
```

Body에 파라미터 전달시, JSON 형식이므로 아래 헤더를 추가해야한다.
```
Content-Type : application/json
```

# Response
### 성공
Http Status Code가 2xx 이며, 각 API별 JSON 형식의 응답을 반환한다.

### 실패
HTTP Status Code가 2xx 이외의 경우는 아래 형식의 JSON으로 반환된다.

|Name|Type|Description|
|-----|------|---------------|
| code | String | Error code |
| message | String | Error message |
| value | Object | 부가 정보<br> 오류 코드마다 부가정보가 다름(각 API 페이지 참고) |

예)
```
{
    "code" : "INVALID_PARAMETER",
    "message" : "name is missing",
    "value" : null
}
```
#### Common Error Code

아래 오류는 모든 API에서 발생할 수 있으며, API 개별 발생 가능한 에러는 각 API 페이지를 참고한다.

| HTTP Status | code | message |
|---|---|---|
| 400 | BAD_REQEUEST | bad request |
| 401 | UNAUTHORIZED | authentication failed |
| 403 | FORBIDDEN | forbidden |
| 403 | LIMIT_EXCEDEED | limit exceeded |
| 404 | NOT_FOUND | not found |
| 405 | METHOD_NOT_ALLOWED | method not allowed |
| 406 | NOT_ACCEPTABLE | not acceptable |
| 409 | CONFLICT | conflict or duplicate  |
| 429 | TOO_MANY_REQUESTS | too many requests |
| 500 | INTERNAL_SERVER_ERROR | internal server error |
| 503 | SERVICE_UNAVAILABLE | service unavailable |
| 400 | INVALID_PARAMETER | invalid parameter[ : detail] |

# Authorization

Bearer 형식의 인증 타입을 사용한다.

```
Authorization: Bearer {token}
```

기본적으로 Access Token을 사용하나, Token 만료 시 Request Token을 사용한 Refresh가 요구된다.


# Image Upload

이미지는 다음과 같은 방식으로 업로드가 이루어진다.

1. 이미지 업로드 요청 (https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-%E2%80%90-create)
2. 실제 이미지 업로드 (https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-%E2%80%90-upload)

- 이미지 업로드 요청
  - 일반적인 API와 동일한 방식으로 업로드 요청을 진행한다.
- 실제 이미지 업로드
  - 다음과 같은 형식의 Request Header를 추가해야 한다.
```
Content-Type: multipart/form-data; boundary="$boundary”
```

자세한 사항은 하단의 Request Example을 참고하라.
```
POST /v1/photo/100
Host: ...
Authorization: Bearer ...
Content-Length: 223
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
----WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="Filedata"; filename="xxx.jpg"
Content-Type: image/jpeg
(data)
----WebKitFormBoundary7MA4YWxkTrZu0gW--
```
