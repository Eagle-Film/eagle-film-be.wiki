이미지를 처리 요청을 취소한다.

(주의: 이미지 처리 요청을 취소해도, 이미지 처리 요청에 대한 제한에는 여전히 반영된다.)

## Request
#### Request URL
```
DELETE http://[host]/v1/photo-request
```

#### Request Header
[Authorize Header](https://github.com/Eagle-Film/eagle-film-be/wiki/Authorization-Token-Resource)

## Response
### Success
##### Status 204

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 404 | NOT_EXIST_REQUEST | 현재 처리중인 요청이 없음 |

