## [GET] 프로젝트 정보

<br>
<br>

| 메소드 |       경로       | 설명 |
| :----: | :--------------: | :--: |
|  GET  | /project/:project_idx | 프로젝트 대기 화면에서 프로젝트 정보 보여주기 |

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

| key          | 설명                 | 타입 | 비고     |
| ------------ | -------------------- | ---- | -------- |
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
    "message": "프로젝트 정보 출력 성공",
    "data": {
        "project_name": "프로젝트1",
        "project_comment": "한 마디는 비워둘 수 있습니다.",
        "project_code": "d7bfp2gxpi"
    }
}
```
- project_name : 프로젝트 이름
- project_comment : 호스트 한 마디
- project_code: 프로젝트 참여 코드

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

