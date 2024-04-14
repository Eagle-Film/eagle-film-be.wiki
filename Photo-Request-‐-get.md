단건 사진 요청의 내역을 가져온다.

## Request
#### Request URL
```
GET https://[host]/v1/photo-request/{requestId}
```

#### Request Header
[Authorize Header](https://github.com/Eagle-Film/eagle-film-be/wiki/Authorization-Token-Resource)

#### Path Variable
| Name | Type | Mandatory | Note |
| --- | --- | --- | --- |
| requestId | String | N | 조회하려는 이미지 처리 요청 id |

## Response
### Success
##### Status 200

[Photo Request](https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-Request-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 403 | NO_PERMISSION | 해당 요청에 접근할 수 없는 경우 |