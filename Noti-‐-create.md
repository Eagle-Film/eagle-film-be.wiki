이미지 처리 관련 노티를 구독한다.

웹 푸시를 사용하며, FCM을 이용하여 노티를 전송하므로, 해당 스펙에 맞는 토큰을 요구한다.

## Request
#### Request URL
```
POST http://[host]/v1/noti
```

#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| notiToken | String | Y | 노티 구독용 토큰 |

## Response
### Success
##### Status 201

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 400 | INVALID_TOKEN | 비 정상적인 토큰 |

