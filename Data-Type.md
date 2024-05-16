## OAuth 제공자 (OAuthProvider)
| Value | Description | Note |
| --- | --- | --- |
| KAKAO | [Kakao OAuth](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api) | |
| NAVER | [Naver OAuth](https://developers.naver.com/docs/login/api/api.md) | |
| GOOGLE | [Google OAuth](https://developers.google.com/identity/protocols/oauth2?hl=ko) | |

## 이미지 요청 상태 (RequestStatus)
| Value | Description | Note |
| --- | --- | --- |
| NOT_REQUESTED | 이미지 요청이 이루어지지 않은 상태 | |
| WAITING | 이미지 요청이 생성되었으나, 아직 Node의 할당을 받지 못한 상태 | |
| PROCESSING | 이미지 처리 중 | |
| ERROR | 이미지 처리 과정에서 에러 발생 | |
| COMPLETED | 이미지 처리 완료 | |

## 이미지 상태 (ImageStatus)
| Value | Description | Note |
| --- | --- | --- |
| NOT_UPLOADED | 이미지 메타데이터는 생성되었으나, 실제 이미지가 업로드 되지 않은 경우 | |
| UPLOADED | 업로드 된 이미지 | |
| PROCESSED | 처리가 된 이미지 | |

## 이미지 처리 타입 (ImageProcessType)
| Value | Descrpition | Note |
| --- | --- | --- |
| MALE | 남성 | |
| FEMALE | 여성 | |