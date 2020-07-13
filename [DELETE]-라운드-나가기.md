## [DELETE] 라운드 나가기



| 메소드 | 경로                     | 설명                                     |
| ------ | ------------------------ | ---------------------------------------- |
| DELETE | round/leave | 유저가 라운드에 참여하고 있는 정보 삭제. |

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


### Request Header

```
{
    "Content-Type": "application/json"
}
```



### Request Query

| key        | 설명          | 타입 | 비고     |
| ---------- | ------------- | ---- | -------- |
| :user_idx  | 유저 인덱스   | INT  | NOT NULL |
| :round_idx | 라운드 인덱스 | INT  | NOT NULL |





## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "유저가 성공적으로 라운드를 나갔습니다.",
    
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "라운드에 유저가 나간 처리를 실패하였습니다."
}
```



### ㅤ

### ㅤ