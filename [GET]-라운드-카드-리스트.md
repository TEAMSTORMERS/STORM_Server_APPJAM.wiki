## [GET] 라운드 카드 리스트

<br>
<br>


| 메소드 | 경로                        | 설명                                  |
| ------ | --------------------------- | ------------------------------------- |
| GET    | round/cardList/:project_idx/:round_idx | 라운드 카드 리스트 정보들을 가져온다. |


<br>
<br>



### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |
| :round_idx   | 라운드 인덱스   | INT  | NOT NULL |


<br>
<br>


## Response



<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "라운드 카드 정보 출력 성공",
    "data": {
        "project_name": "프로젝트1",
        "round_number": 1,
        "round_purpose": "라운드 목표는 필수입니다",
        "round_time": 10,
        "card_list": [
            {
                "card_idx": 1,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/1111111111111.png",
                "card_txt": ""
            },
            {
                "card_idx": 2,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/2222222222222.png",
                "card_txt": ""
            },
            {
                "card_idx": 3,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/33333333333333.png",
                "card_txt": ""
            },
            {
                "card_idx": 4,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/44444444444444.png",
                "card_txt": ""
            }
        ]
    }
}
```
- project_name: 프로젝트 이름
- round_number: 해당 라운드가 몇 라운드인지
- round_purpose: 라운드 목표
- round_time: 라운드 소요 시간
- card_list: 라운드 카드 리스트
- card_idx: 카드 인덱스
- card_img: 카드 이미지
- card_txt: 카드 텍스트

<br>ㅤ

<b> < Fail >


1. 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```