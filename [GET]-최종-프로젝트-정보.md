## [GET] 최종 프로젝트 정보



| 메소드 | 경로             | 설명                               |
| ------ | ---------------- | ---------------------------------- |
| GET    | project/finalInfo/:project_idx | 최종 프로젝트의 정보들을 가져온다. |



### Request Header

```
{
    "Content-Type": "application/json"
}
```



### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "최종 정리 뷰 라운드 별 모든 정보 받아오기 성공.",
    "data":{
        "project_name": "프로젝트 제목",
        "project_date": "2020-07-07",
        "round_count": 7,
        "project_participants_list": [
             "http://~",
             "http://~",
             "http://~",
             "http://~"
        ]
     }
}
```

+ project_name: 프로젝트 제목
+ project_date: 프로젝트 시작 날짜/시간
+ round_count: 총 라운드 갯수
+ project_participants_list: 프로젝트 참여 유저 이미지 리스트

#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "최종 프로젝트 정보를 가져오는데에 실패했습니다."
}
```



### ㅤ

### ㅤ