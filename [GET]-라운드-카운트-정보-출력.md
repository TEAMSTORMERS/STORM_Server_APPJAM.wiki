## [GET] 라운드 카운트 정보 출력

| 메소드 |       경로       | 설명 |
| :----: | :--------------: | :--: |
|  GET   | /round/count/:project_idx | 라운드 설정 화면에서 몇 라운드인지 라운드 수 정보 출력하기 |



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
  "message": "라운드 카운트 정보 출력 성공",
  "round_count" : 1
}
```

* round_count : 현재 몇 라운드인지를 나타내는 수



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
  "message": "라운드 카운트 정보 출력 실패"
}
```

