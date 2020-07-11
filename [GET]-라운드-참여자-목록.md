## [GET] 라운드 참여자 목록

| 메소드 |            경로             | 설명 |
| :----: | :-------------------------: | :--: |
|  GET   | round/memberList/:round_idx | 라운드 참여 목록 받아오기 |



### Request Header

```
{
 "Content-Type": "application/json"
}
```



### Request Query

| key          | 설명                 | 타입 | 비고     |
| ------------ | -------------------- | ---- | -------- |
| :round_idx | 해당 라운드 인덱스 | INT  | NOT NULL |



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "라운드 참여자 목록 출력 성공"
  "rount_participants_list": [
     {
         "user_name": "조충범"
         "user_img": "http://~"
     },
    {
         "user_name": "조충범"
         "user_img": "http://~"
     },
    {
         "user_name": "조충범"
         "user_img": "http://~"
     }
  ]
}
```

- rount_participants_list: 라운드 참여자들 목록
- user_name: 라운드 참여자의 이름
- user_img: 라운드 참여자의 프로필 이미지


< Fail >

- 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

- 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "라운드 참여자 목록 출력 실패"
}
```

