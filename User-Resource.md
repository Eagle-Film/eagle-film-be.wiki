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
| requestStatus | [RequestStatus](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9A%94%EC%B2%AD-%EC%83%81%ED%83%9C-requeststatus) | 요청 상태 | |
| createYmdt | Datetime(Long_timeMillis) | 계정 생성 일시 | |
| requestYmdt | Datetime(Long_timeMillis) | 이미지 요청 일시 | |

### Methods