## [POST] 카드 스크랩



| 메소드 | 경로                    | 설명                    |
| ------ | ----------------------- | ----------------------- |
| POST   | .../... | 해당 카드를 스크랩한다. |




## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "해당 카드를 스크랩하였습니다.",
    "data": {
           "user_idx": 0,
           "card_idx": 1
        }
}
```

- user_idx: 유저 인덱스
- card_idx: 카드 인덱스

#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "해당 카드 스크랩 하는데에 실패했습니다."
}
```



### ㅤ

### ㅤ