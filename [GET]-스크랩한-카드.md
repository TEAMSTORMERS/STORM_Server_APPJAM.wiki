## [GET] 스크랩한 카드

<br>
<br>


| 메소드 | 경로                       | 설명                                                         |
| ------ | -------------------------- | ------------------------------------------------------------ |
| GET    | /project/finalScarpList/:user_idx/:project_idx | 최종 정리 뷰에서 해당 프로젝트에서 스크랩한 모든 카드 리스트 불러오기 |



<br>
<br>


### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :user_idx    | 유저 인덱스     | INT  | NOT NULL |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |


<br>
<br>


### Response


<b> < Success > </b>

```json
{
    "status": 200,
    "success": true,
    "message": "최종 정리 뷰 라운드 별 모든 정보 받아오기 성공.",
    "data": {
        "project_name": "테스트 프로젝트",
        "scrap_count": 2,
        "card_item": [
            {
                "card_idx": 37,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/1594792139376.png",
                "card_txt": ""
            },
            {
                "card_idx": 38,
                "card_img": "https://sopt-26-server.s3.ap-northeast-2.amazonaws.com/images/1594792138418.png",
                "card_txt": ""
            }
        ]
    }
}
```
+ project_name: 프로젝트 제목
+ scrap_count: 해당 프로젝트에서 스크랩한 갯수
+ card_item: 스크랩한 카드 리스트
+ card_idx: 카드 인덱스
+ card_img: 카드 이미지
+ card_txt: 카드 텍스트

<br>

<b> < Fail > <b>


1. 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "프로젝트에서 스크랩한 카드들의 정보를 가져오는데에 실패했습니다."
}
```



### ㅤ

### ㅤ