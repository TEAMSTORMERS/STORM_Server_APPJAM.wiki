## [GET] 프로젝트 참여자 목록

| 메소드 |       경로       | 설명 |
| :----: | :--------------: | :--: |
|  GET  | .../:project_idx | 프로젝트 대기 화면에서 프로젝트 참여자 목록 보여주기 |



### Request Header

```
{
 "Content-Type": "application/json"
}
```



### Request Query

| key          | 설명                 | 타입 | 비고     |
| ------------ | -------------------- | ---- | -------- |
| :project_idx | 해당 프로젝트 인덱스 | INT  | NOT NULL |



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "프로젝트 참여자 목록 출력 성공",
  "project_participants_list": [
    {
       "project_participant_img" : "",
       "project_participant_name" : ""
    },
    {
       "project_participant_img" : "",
       "project_participant_name" : ""
    }
  ]
}
```

- project_participants_list : 프로젝트 참여자들 목록
- project_participant_img : 프로젝트 참여자의 프로필 이미지
- project_participant_name : 프로젝트 참여자의 이름

**ㅤ**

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
  "message": "프로젝트 참여자 목록 출력 실패"
}
```

