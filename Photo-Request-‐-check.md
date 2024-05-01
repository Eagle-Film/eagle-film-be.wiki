특정 사진 요청에 대한 상태를 확인한다.

## Request
#### Request URL
```
GET https://[host]/v1/photo-request/check (최신 요청의 결과 확인)
GET https://[host]/v1/photo-request/check/{requestId} (특정 요청에 대한 결과 확인)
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

```
{
  "requestStatus": RequestStatus 
}
```

| Name | Type | Description |
| --- | --- | --- |
| requestStatus | [RequestStatus](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9A%94%EC%B2%AD-%EC%83%81%ED%83%9C-requeststatus) | 이미지 처리 상태 |


### Error
| HTTP Status | Code | Description |
|---|---|---|
| 403 | NO_PERMISSION | 해당 요청에 접근할 수 없는 경우 |
| 404 | NOT_EXIST_REQUEST | 요청이 존재하지 않는 경우 |