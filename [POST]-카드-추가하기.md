## [POST] 카드 추가하기



| 메소드 | 경로                       | 설명             |
| ------ | -------------------------- | ---------------- |
| POST   | /card | 카드를 추가한다. |



### Request Header

```
{
    "Content-Type": "application/json"
}
```




### Request Body

```
{
   "user_idx": 1,
   "project_idx": 1,
   "round_idx": 1,
   "card_img": "",
   "card_txt" : "고양이랑 같이 커피를 마실 수 있는 곳!"
}
```
- user_idx: 유저 인덱스
- project_idx: 프로젝트 인덱스
- round_idx: 라운드 인덱스
- card_img: 카드 이미지 (이미지가 존재할 경우 텍스트 null)
- card_txt: 카드 텍스트 (텍스트가 존재할 경우 이미지 null)



## Response



### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 추가 성공",
    
}
```



#### ㅤ

### < Fail >


- 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 추가 실패"
}
```



### ㅤ

### ㅤ