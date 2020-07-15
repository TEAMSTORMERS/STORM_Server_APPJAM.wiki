## [POST] 카드 메모 추가

<br>
<br>


| 메소드 | 경로                    | 설명                         |
| ------ | ----------------------- | ---------------------------- |
| POST   | /card/memo | 해당 카드에 메모를 추가한다. |

<br>
<br>


### Request Header

```
{
    "Content-Type": "application/json"
}
```

<br>
<br>


### Request Body
```
{
 "user_idx": INT,
 "card_idx": INT,
 "memo_content" : STRING
}
```
* 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
* user_idx : 사용자 인덱스
* card_idx : 카드 인덱스
* memo_content : 메모 내용


<br>
<br>


### Response
<b> < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "카드 메모 입력이 성공적으로 이루어졌습니다.",
}
```
<br>

<b> < Fail >


1. 통신 실패 

```json
{
    "status": 400,
    "success": false,
    "message": "카드 메모 입력에 실패했습니다."
}
```
