현재 GPU가 IDLE상태인지 확인한다.

GPU 서버당 GPU 1대를 가정한다.


## Request
#### Request URL
```
GET http://[host]/v1/gen/checkidle
```


## Response
### Success
##### Status 200

### Resource Representation

```
{
  "idle": Bool,
}
```

| Property | Type | Description | Note |
|---------------|------------------------------------|-----------------------------------------------------|----------|
| idle | Bool | If idle, true. Ow, false.  | |



### Error
| HTTP Status | Code | Description |
|---|---|---|
| 500 | NOT_AVAILABLE | 지원하지 않는 OAuth Provider |
