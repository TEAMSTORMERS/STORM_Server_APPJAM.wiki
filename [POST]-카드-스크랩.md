## [POST] 카드 스크랩



| 메소드 | 경로                    | 설명                    |
| ------ | ----------------------- | ----------------------- |
| POST   | /card/scrap | 해당 카드를 스크랩한다. |



### Request Body

```javascript
{
  "card_idx": INT,
  "user_idx": INT
}
```

* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* card_idx : 카드 인덱스
* user_idx : 사용자 인덱스


## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 스크랩 성공",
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
    "message": "카드 스크랩 실패"
}
```


### ㅤ

### ㅤ