## [GET] 스크랩한 카드



| 메소드 | 경로                       | 설명                                                         |
| ------ | -------------------------- | ------------------------------------------------------------ |
| GET    | .../:user_idx/:project_idx | 최종 정리 뷰에서 해당 프로젝트에서 스크랩한 모든 카드 리스트 불러오기 |



### Request Header

```
{
    "Content-Type": "application/json"
}
```



### Request Query

| key          | 설명            | 타입 | 비고     |
| ------------ | --------------- | ---- | -------- |
| :user_idx    | 유저 인덱스     | INT  | NOT NULL |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "최종 정리 뷰 라운드 별 모든 정보 받아오기 성공.",
    "data": [
        {
            "project_name": "프로젝트 제목",
            "scrap_count": 5,
            "card_item": [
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
                "card_img": "http://~",
                "card_txt": ""
               },
               {
                "card_idx": 4,
                "card_img": "",
                "card_txt": "텍스트가 있으면"
               },
                {
                "card_idx": 5,
                "card_img": "",
                "card_txt": "이미지가 없지!"
               }
            ]
        },
        {
            "project_name": "프로젝트 제목2",
            "scrap_count": 4,
            "card_item": [
               {
                "card_idx": 6,
                "card_img": "http://~",
                "card_txt": ""
               },
               {
                "card_idx": 7,
                "card_img": "http://~",
                "card_txt": ""
               },
               {
                "card_idx": 8,
                "card_img": "http://~",
                "card_txt": ""
               },
               {
                "card_idx": 9,
                "card_img": "http://~",
                "card_txt": ""
               }
            ]
        }
    ]
}
```
+ project_name: 프로젝트 제목
+ scrap_count: 해당 프로젝트에서 스크랩한 갯수
+ card_item: 스크랩한 카드 리스트

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "프로젝트에서 스크랩한 카드들의 정보를 가져오는데에 실패했습니다."
}
```



### ㅤ

### ㅤ