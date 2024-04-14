이미지

### Resource Representation (Photo)
```
{
  "imageId": String,
  "requestId": String,
  "userId" : String,
  "imageUrl": String,
  "imageType": ImageType
  "createYmdt": Datetime
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| imageId | String | 이미지 ID | |
| requestId | String | 요청 ID | Nullable |
| userId | String | 사용자 ID | |
| imageUrl | String | 이미지 링크 | |
| imageType | ImageType | 이미지 타입 | |
| createYmdt | Datetime(Long_timeMillis) | 이미지 생성 일시 | |

### Methods


---
이미지 업로드 요청

### Resource Representation (Photo Upload Request)

```
{
  "imageId": String
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| imageId | String | 이미지 ID | |