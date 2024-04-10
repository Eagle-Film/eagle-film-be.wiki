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
| provider | OAuthProvider | Y | 요청한 OAuth2 Provider |
| authorizationCode | String | Y | 로그인을 수행한 OAuth2 Provider에서 발급한 code |


#### Request Example

```json
{
  "provider" : "KAKAO",
  "authorizationCode" : "abcdefghijklmnop12345678"
}
```

## Response
### Success
##### Status 200
[Authorization Token]()

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 400 | NOT_SUPPORTED_PROVIDER | 지원하지 않는 OAuth Provider |
| 400 | INVALID_CODE | 잘못된 Code |

