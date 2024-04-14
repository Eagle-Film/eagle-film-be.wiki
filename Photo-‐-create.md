이미지를 업로드 하기 위한 링크 요청을 한다.

이미지 업로드의 구체적인 Flow는 해당 문서를 참고 한다.

이미지 업로드에는 계정 당 제한이 있다. (총 이미지 업로드 제한/이미지 업로드 시도 제한)

## Request
#### Request URL
```
POST http://[host]/v1/photo/request
```

#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| loginType | LoginType | Y | 로그인 타입 |
| payload | Payload (하단 참고) | Y | 로그인 요청 관련 정보 |

## Response
### Success
##### Status 201

```
{
  "imageId": String
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| imageId | String | 이미지 ID | |

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 429 | TOTAL_MAX_IMAGE_EXCEED | 1인당 최대 이미지 수 제한 |

