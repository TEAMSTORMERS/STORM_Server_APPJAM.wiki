## [POST] 카드 메모 추가



| 메소드 | 경로                    | 설명                         |
| ------ | ----------------------- | ---------------------------- |
| POST   | .../:user_idx/:card_idx | 해당 카드에 메모를 추가한다. |



### Request Header

```
{
    "Content-Type": "application/json"
}
```



### Request Query

| key       | 설명        | 타입 | 비고     |
| --------- | ----------- | ---- | -------- |
| :user_idx | 유저 인덱스 | INT  | NOT NULL |
| :card_idx | 카드 인덱스 | INT  | NOT NULL |



### Request Body

```
{
   "memo_content": "이 카드의 메모를 ~로 입력합니다."
}
```





## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 메모 입력이 성공적으로 이루어졌습니다.",
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 메모 입력에 실패했습니다."
}
```



### ㅤ

### ㅤ