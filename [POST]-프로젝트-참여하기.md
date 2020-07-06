## [POST] 프로젝트 참여하기

| 메소드 |  경로   |                    설명                     |
| :----: | :-----: | :-----------------------------------------: |
|  POST  | .../... | 해당 유저가 참여한 프로젝트의 목록 보여주기 |







### Request Header

```
{
 "Content-Type": "application/json"
}
```







### Request Body

```javascript
{
  "user_idx": INT,
  "project_code": STRING
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_idx : 사용자 인덱스
* project_code : 프로젝트 참여 코드



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "프로젝트 참여 성공",
  "data" :[
      {
          "project_idx" : 1
      }
   ]
}
```

- project_idx: 프로젝트 인덱스

**ㅤ**

< Fail >

- 데이터 누락

```javascript
{
  "status": ★400,
  "success": false,
  "message": "이미 프로젝트가 진행중입니다."
}
```

- 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "유효하지 않은 코드입니다."
}
```

- 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "프로젝트 참여 실패"
}
```

