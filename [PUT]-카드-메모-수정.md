## [PUT] 카드 메모 수정



| 메소드 | 경로                    | 설명                           |
| ------ | ----------------------- | ------------------------------ |
| PUT    | .../:user_idx/:card_idx | 유저가 입력한 메모를 수정한다. |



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
   "memo_content": "이 카드의 메모를 ~로 수정합니다."
}
```





## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 메모 수정이 성공적으로 이루어졌습니다.",
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 메모 수정에 실패했습니다."
}
```



### ㅤ

### ㅤ