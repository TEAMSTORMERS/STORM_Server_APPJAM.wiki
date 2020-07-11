## [PUT] 카드 메모 수정



| 메소드 | 경로                    | 설명                           |
| ------ | ----------------------- | ------------------------------ |
| PUT    | /card/memo | 유저가 입력한 메모를 수정한다. |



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
   "card_idx": INT,
   "memo_content": STRING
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