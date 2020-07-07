## [POST] 프로젝트 추가하기

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
|  POST  | .../... | HOST가 새로운 프로젝트를 추가하기 |







### Request Header

```
{
 "Content-Type": "application/json"
}
```







### Request Body

```javascript
{
  "project_name": STRING,
  "project_comment": STRING,
  "user_idx" : INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* project_name : 프로젝트 명
* project_comment : 호스트 한 마디
* user_idx : 사용자 인덱스



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "프로젝트 생성 성공",
  "data" :{
          "project_code" : "Xlwk25sdjwpsPsJ",
          "project_idx" : 0
      }
   
}
```

- project_code: 프로젝트 참여 코드
- project_idx: 프로젝트 인덱스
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
  "message": "프로젝트 생성 실패"
}
```

