## [GET] 라운드 카드 리스트



| 메소드 | 경로                        | 설명                                  |
| ------ | --------------------------- | ------------------------------------- |
| GET    | round/cardList/:project_idx/:round_idx | 라운드 카드 리스트 정보들을 가져온다. |



### Request Header

```
{
    "Content-Type": "application/json"
}
```



### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |
| :round_idx   | 라운드 인덱스   | INT  | NOT NULL |





## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "해당 라운드 카드 리스트 정보들을 불러오는데에 성공했습니다.",
    "data": {
        "project_name": "프로젝트 명",
        "round_number": 3,
        "round_purpose": "라운드 목표",
        "round_time": "10:00",
        "card_list": [
          {
            "card_idx": 1,
            "card_img": "http://~",
            "card_txt": ""
          },
          {
            "card_idx": 2,
            "card_img": "http://~",
            "card_txt": ""
          },
          {
            "card_idx": 3,
            "card_img": ""
            "card_txt": "텍스트가 있으면"
          },
          {
            "card_idx": 4,
            "card_img": ""
            "card_txt": "이미지가 없지!"
          }
      ]
}

}
```
- project_name: 프로젝트 명
- round_number: 해당 라운드
- round_purpose: 라운드 목표
- round_time: 라운드 소요 시간
- card_list: 라운드 카드 리스트
- card_idx: 카드 인덱스
- card_img: 카드 이미지
- card_txt: 카드 텍스트

#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "해당 라운드 카드 리스트 정보들을 불러오는데에 실패했습니다."
}
```



### ㅤ

### ㅤ