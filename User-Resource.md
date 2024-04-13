사용자 정보

### Resource Representation
```
{
  "userId" : String,
  "userName": String,
  "requestStatus": RequestStatus,
  "createYmdt": Datetime,
  "requestYmdt": Datetime,
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| userId | String | 사용자 ID | |
| userName | String | 사용자 이름 | |
| requestStatus | [RequestStatus]() | 요청 상태 | |
| createYmdt | Datetime(Long_timeMillis) | 계정 생성 일시 | |
| requestYmdt | Datetime(Long_timeMillis) | 이미지 요청 일시 | |

### Methods