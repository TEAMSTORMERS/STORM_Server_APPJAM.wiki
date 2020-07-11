## [POST] 라운드 설정

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
|  POST  | round/setting | 라운드 목표, 소요 시간 설정하기 |



### Request Header

```
{
 "Content-Type": "application/json"
}
```



### Request Body

```
{
   "project_idx" : INT,
   "round_purpose": STRING,
   "round_time": STRING
}
```

- project_idx : 프로젝트 인덱스
- project_purpose : 라운드 목표
- project_time : 라운드 소요 시간



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "라운드 설정 성공"
}
```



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
  "message": "라운드 설정 실패"
}
```

