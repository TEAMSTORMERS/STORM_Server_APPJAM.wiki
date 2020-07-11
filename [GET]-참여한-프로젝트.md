## [GET] 참여한 프로젝트

| 메소드 |     경로      |                    설명                     |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /project/:user_idx | 해당 유저가 참여한 프로젝트의 목록 보여주기 |


### Request Header

```
{
 "Content-Type": "application/json"
}
```


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 각 유저의 idx 값 | INT  | NOT NULL |


### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "참여한 프로젝트의 리스트 조회 성공",
  "data" :[
      {
        "project_idx": 0,
     	"project_name": "유리병과 베개의 공통점",
      	"project_card": [
            "http://~",
            "http://~",
            "http://~",
            "http://~"
      	]
      },
      {
        "project_idx": 1,
     	"project_name": "두 번째 프로젝트 이름",
      	"project_card": [
            "http://~",
            "http://~",
            "http://~",
            "http://~"
      	]
      }
   ]
}
```

- project_idx: 프로젝트 인덱스
- project_name: 프로젝트 이름
- project_card: 해당 프로젝트의 모든 카드가 저장된 위치(링크) // 개수는 프로젝트마다 다름

**ㅤ**

< Fail >

- 데이터 누락

```
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다"
}
```

- 서버 에러

```
{
  "status": 500,
  "success": false,
  "message": "참여 프로젝트 정보 업데이트 실패"
}
```