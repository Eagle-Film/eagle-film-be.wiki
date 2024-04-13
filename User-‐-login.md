사용자가 접근하기 위한 토큰 값을 요청한다.
OAuth를 사용한 로그인을 사용하므로, 별도의 회원가입 API는 사용하지 않는다.

OAuth 로그인 방식은 각 OAuth 로그인 방식을 사용한다.

## Request
#### Request URL
```
POST http://[host]/v1/user/login
```

#### Path Parameters

#### Request Body
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| loginType | LoginType | Y | 로그인 타입 |
| payload | Payload (하단 참고) | Y | 로그인 요청 관련 정보

##### loginType = LOGIN 시 Payload 구조
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| provider | [OAuthProvider](https://github.com/Eagle-Film/eagle-film-be/wiki/Data-Type#oauth-%EC%A0%9C%EA%B3%B5%EC%9E%90-oauthprovider) | Y | 요청한 OAuth2 Provider |
| authorizationCode | String | Y | 로그인을 수행한 OAuth2 Provider에서 발급한 code |

##### loginType = REFRESH 시 Payload 구조
| Name | Type | Mandatory | Description |
| -------------- | ----- | -------- | -------------------------------- |
| refreshToken | String | Y | Refresh Token 정보 |

#### Request Example

```json
{
  "loginType": "LOGIN",
  "payload": {
    "provider" : "KAKAO",
    "authorizationCode" : "abcdefghijklmnop12345678"
  }
}
```

## Response
### Success
##### Status 200
[Authorization Token](https://github.com/Eagle-Film/eagle-film-be/wiki/Authorization-Token-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 400 | NOT_SUPPORTED_PROVIDER | 지원하지 않는 OAuth Provider |
| 400 | INVALID_CODE | 잘못된 Code |
| 401 | INVALID_REFRESH_TOKEN | 잘못된 Refresh Token |

