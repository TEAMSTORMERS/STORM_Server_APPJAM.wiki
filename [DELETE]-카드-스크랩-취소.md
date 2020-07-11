## [DELETE] 카드 스크랩 취소



| 메소드 | 경로                    | 설명                          |
| ------ | ----------------------- | ----------------------------- |
| DELETE | /card/scrap/:user_idx/:card_idx | 해당 카드 스크랩을 취소한다.. |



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





## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "해당 카드 스크랩을 취소하였습니다.",
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "해당 카드 스크랩을 취소 하는데에 실패했습니다."
}
```



### ㅤ

### ㅤ