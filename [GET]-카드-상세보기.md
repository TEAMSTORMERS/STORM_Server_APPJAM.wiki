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
        "scrap_flag": 0,
        "memo_content": "카드에 입력된 메모는 ~입니다."
    }
}
```

- card_idx: 카드 인덱스
- card_img: 카드 이미지
- user_img: 카드를 생성한 유저 이미지
- scrap_flag: 스크랩이 되어 있으면 1, 되어있지 않다면 0 값을 보내준다.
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