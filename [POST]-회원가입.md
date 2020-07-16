## [POST] 회원가입

<br>
<br>

![회원가입](https://user-images.githubusercontent.com/55133871/87723517-e370f580-c7f4-11ea-800f-139fc027d03e.png)

<br>
<br>

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
|  POST  | /user | OpenAPI를 이용한 회원가입 |

<br>
<br>

### Request Header

```
{
 "Content-Type": "multipart/form-data; boundary=<calculated when request is sent>"
}
```

<br>
<br>

### Request Body


```
{
 	"user_name": STRING,
 	"user_token_google": STRING,
 	"user_token_kakao": STRING,
 	"user_img" : FILE
}
```
- 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
- user_name : 사용자 이름
- user_token_google : 구글 token(user_token_kakao에는 NULL 값)
- user_token_kakao : 카카오 token(user_token_google에는 NULL 값)
- user_img : 사용자 프로필 이미지 (fieldname : 'user_img)

<br>
<br>

### Response

<b>< Success ></b>

```javascript
{
  "status": 200,
  "success": true,
  "message": "회원가입 성공",
  "data": 1
}
```
* data : user_idx(INT로 반환됨)

<br>

<b>< Fail ></b>

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```

