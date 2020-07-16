## [DELETE] 프로젝트 나가기

<br>
<br>

> view가 삭제됨에 따라 사용되지 않는 API입니다.

<br>
<br>

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
| DELETE | /project/:user_idx/:project_idx | 프로젝트 대기 화면에서 나가면 프로젝트 참여 명단에서 해당 유저 삭제하기 |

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

### Request Query

| key        | 설명          | 타입 | 비고     |
| ---------- | ------------- | ---- | -------- |
| :user_idx  | 유저 인덱스   | INT  | NOT NULL |
| :project_idx | 프로젝트 인덱스 | INT  | NOT NULL |


<br>
<br>

### Response

<br>

<b> < Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "프로젝트 참여자 목록에서 삭제 완료"
}
```

<br>

<b>< Fail >

1. 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

2. 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```

