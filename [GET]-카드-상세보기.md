## [GET] 카드 상세보기



| 메소드 | 경로                    | 설명                           |
| ------ | ----------------------- | ------------------------------ |
| GET    | /card/memo/:user_idx/:card_idx | 해당 카드의 정보들을 가져온다. |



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
    "message": "카드 상세 정보 조회 성공",
    "data": [
        {
            "card_idx": 1,
            "card_img": "http://~",
            "card_txt": null,
            "memo_content": null,
            "user_img": "http://~",
            "scrap_flag": 0
        }
    ]
}
```
- card_idx: 카드 인덱스
- card_img: 카드 이미지(텍스트가 있으면 이미지는 null)
- card_txt: 카드 텍스트(이미지가 있으면 텍스트는 null)
- memo_content: 메모 내용
- user_img: 카드를 작성한 유저 이미지
- scrap_flag: 스크랩이 되어 있으면 1, 되어있지 않다면 0 값을 보내준다.

#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 상세 정보 조회 실패"
}
```



### ㅤ

### ㅤ