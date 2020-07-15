## [PUT] 카드 메모 수정

<br>
<br>

| 메소드 | 경로                    | 설명                           |
| ------ | ----------------------- | ------------------------------ |
| PUT    | /card/memo | 유저가 입력한 메모를 수정한다. |

<br>
<br>


### Request Body

```
{
   "user_idx": INT,
   "card_idx": INT,
   "memo_content": STRING
}
```





### Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 메모 수정이 성공적으로 이루어졌습니다.",
}
```

<br>


<b> < Fail >


1. 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 메모 수정에 실패했습니다."
}
```



### ㅤ

### ㅤ