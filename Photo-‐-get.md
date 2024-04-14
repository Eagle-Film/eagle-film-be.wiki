이미지의 정보를 조회한다.

## Request
#### Request URL
```
POST http://[host]/v1/photo/{imageNo}
```

## Response
### Success
##### Status 200
[Photo](https://github.com/Eagle-Film/eagle-film-be/wiki/Photo-Resource)

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 404 | IMAGE_NOT_EXIST | 존재하지 않는 이미지 |

