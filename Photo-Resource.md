이미지

### Resource Representation (Photo)
```
{
  "imageId": String,
  "requestId": String,
  "userId" : String,
  "imageUrl": String,
  "imageStatus": ImageStatus,
  "createYmdt": Datetime
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| imageId | String | 이미지 ID | |
| requestId | String | 요청 ID | Nullable |
| userId | String | 사용자 ID | |
| imageUrl | String | 이미지 링크 | |
| imageStatus | [ImageStatus](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%83%81%ED%83%9C-imagestatus) | 이미지 상태/타입 | |
| createYmdt | Datetime(Long_timeMillis) | 이미지 생성 일시 | |

### Methods
