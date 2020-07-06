## [GET] 카드 상세보기



| 메소드 | 경로                    | 설명                           |
| ------ | ----------------------- | ------------------------------ |
| GET    | .../:user_idx/:card_idx | 해당 카드의 정보들을 가져온다. |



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
    "message": "카드 메모 입력이 성공적으로 이루어졌습니다.",
    "data": {
        "card_idx": 0,
        "card_img": "http://~",
        "user_img": "http://~",
        "스크랩 여부": "보류입니다.",
        "memo_content": "카드에 입력된 메모는 ~입니다."
    }
}
```

- card_idx: 카드 인덱스
- card_img: 카드 이미지
- user_img: 카드를 생성한 유저 이미지
- 스크랩 여부: 스크랩 여부를 어떻게 표현할 것인지 보류. 카드도 스크랩 외래키를 추가 해야하나?
- memo_content: 메모 내용

#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 상세정보를 조회하는데에 실패했습니다."
}
```



### ㅤ

### ㅤ