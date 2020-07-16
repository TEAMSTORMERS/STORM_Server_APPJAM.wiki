## [GET] 프로젝트 참여자 목록

<br>
<br>

![라운드참여자목록](https://user-images.githubusercontent.com/55133871/87724608-b6bddd80-c7f6-11ea-89e6-40b12a4a79bd.png)

<br>
<br>

| 메소드 |       경로       | 설명 |
| :----: | :--------------: | :--: |
|  GET  | /project/enter/:project_idx | 프로젝트 대기 화면에서 프로젝트 참여자 목록 보여주기 |


<br>
<br>


### Request Query

| key          | 설명                 | 타입 | 비고     |
| ------------ | -------------------- | ---- | -------- |
| :project_idx | 해당 프로젝트 인덱스 | INT  | NOT NULL |

<br>
<br>

### Response

<br> 

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "프로젝트 참여자 목록 출력 성공",
    "data": [
        {
            "user_name": "testuser1",
            "user_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/89764531234852.png"
        },
        {
            "user_name": "testuser2",
            "user_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/49547219246464.png"
        }
    ]
}
```
- user_name : 프로젝트 참여자의 이름
- user_img : 프로젝트 참여자의 프로필 이미지

<br>

<b>< Fail >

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

