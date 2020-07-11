## [POST] 라운드 참여

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
|  POST  | round/enter | 라운드에 참여할 경우 라운드 참여자 목록에 추가 |



### Request Header

```
{
 "Content-Type": "application/json"
}
```



### Request Body

```
{
  "user_idx": INT,
  "round_idx": INT
}
```

- 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
- user_idx : 사용자 인덱스
- round_idx : 라운드 인덱스



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "라운드 참여자 목록 추가 성공"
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
  "message": "라운드 참여자 목록 추가 실패"
}
```

