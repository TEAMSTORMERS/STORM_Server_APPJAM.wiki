## [PUT] 프로젝트 상태 변경

<br>
<br>

| 메소드 |     경로      |                    설명                     |
| :----: | :-----------: | :-----------------------------------------: |
|  GET   | /project/status/:project_idx | 해당 유저가 참여한 프로젝트의 목록 보여주기 |

<br>
<br>


### Request Query

| key       | 설명             | 타입 | 비고     |
| --------- | ---------------- | ---- | -------- |
| :project_idx | 해당 프로젝트 인덱스 | INT  | NOT NULL |

<br>
<br>

### Response

<br>

<b>< Success >

```javascript
{
    "status": 200,
    "success": true,
    "message": "프로젝트 상태 변경 성공"
}
```


<br>

<b>< Fail >

1. 데이터 누락

```
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다"
}
```

2. 서버 에러

```
{
  "status": 500,
  "success": false,
  "message": "서버 에러"
}
```