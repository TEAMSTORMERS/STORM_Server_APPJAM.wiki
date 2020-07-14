## [GET] 참여한 프로젝트

| 메소드 |     경로      |                    설명                     |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /project/:user_idx | 해당 유저가 참여한 프로젝트의 목록 보여주기 |


### Request Header

```
{
 "Content-Type": "application/json"
}
```


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :user_idx | 각 유저의 idx 값 | INT  | NOT NULL |


### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "참여한 프로젝트의 리스트 조회 성공",
    "data": [
        {
            "project_idx": 3,
            "project_name": "peace",
            "card_list": [
                {
                    "card_img": "ㅁㅁㅁㅁ",
                    "card_txt": ""
                },
                {
                    "card_img": null,
                    "card_txt": "ㅁㅁㅁㅁ"
                }
            ]
        },
        {
            "project_idx": 4,
            "project_name": "dsfasf",
            "card_list": [
               {
                    "card_img": "ㅁㅁㅁㅁ",
                    "card_txt": ""
                },
                {
                    "card_img": null,
                    "card_txt": "ㅁㅁㅁㅁ"
                }
            ]
        },
    ]
}
```
- project_idx: 프로젝트 인덱스(project_idx)
- project_name: 프로젝트 이름(project_name)
- card_img: 해당 프로젝트의 카드 이미지
- card_txt: 해당 프로젝트의 카드 텍스트

**ㅤ**

< Fail >

- 데이터 누락

```
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다"
}
```

- 서버 에러

```
{
  "status": 500,
  "success": false,
  "message": "참여 프로젝트 정보 업데이트 실패"
}
```