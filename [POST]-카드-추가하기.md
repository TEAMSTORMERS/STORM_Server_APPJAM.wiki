## [POST] 카드 추가하기



| 메소드 | 경로                       | 설명             |
| ------ | -------------------------- | ---------------- |
| POST   | .../| 카드를 추가한다. |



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



### Request Body

```
{
   "user_idx": 0,
   "project_idx": 1,
   "card_img": "5Sbcxbm~~클라가 보내주는 이미지 어떻게 처리하는지 일단 보류"
}
```
- user_idx: 유저 인덱스
- project_idx: 프로젝트 인덱스
- card_img: 클라에서 보내준 이미지 디비에 저장.



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 추가하기를 성공했습니다.",
    
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 추가하기를 실패했습니다."
}
```



### ㅤ

### ㅤ