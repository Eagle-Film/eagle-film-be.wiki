이미지를 업로드 한다.

해당 API는 JSON 을 사용하지 않으며, 해당 API를 통해 이미지를 업로드 하는 것은 다음 문서를 참고할 것.

## Request
#### Request URL
```
POST http://[host]/v1/photo/{ImageId}
```

## Response
### Success
##### Status 201

### Error
| HTTP Status | Code | Description |
|---|---|---|
| 400 | ALREADY_UPLOADED | 이미 처리 완료된 이미지 |

