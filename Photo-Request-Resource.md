이미지 요청

현재 구조로는 1 유저 1 요청이나, 이후 구조 확장을 고려하여 작성함.

### Resource Representation
```
{
  "requestId": String,
  "userId" : String,
  "imageProcessType": ImageProcessType,
  "requestStatus": RequestStatus,
  "createYmdt": Datetime,
  "updateYmdt": Datetime,
  "originalImages": List[Photo],
  "resultImage": Photo
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| requestId | String | 요청 ID | |
| userId | String | 사용자 ID | |
| imageProcessType | [ImageProcessType](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%ED%83%80%EC%9E%85-imageprocesstype) | 이미지 요청 타입 |
| requestStatus | [RequestStatus](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9A%94%EC%B2%AD-%EC%83%81%ED%83%9C-requeststatus) | 요청 상태 | |
| createYmdt | Datetime(Long_timeMillis) | 요청 생성 일시 | |
| updateYmdt | Datetime(Long_timeMillis) | 요청 정보 변경 일시 | 현재는 RequestStatus 변경 이외에, updateStatus 미 변경 |
| originalImages | List[[Photo](https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-Resource)] | 이미지 목록 | |
| resultImage | [Photo](https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-Resource) | 완료 이미지 (단, requestStatus = COMPLETED 인 경우에만 값이 입력 됨. |

### Methods