## [DELETE] 프로젝트 나가기

| 메소드 |  경로   | 설명 |
| :----: | :-----: | :--: |
| DELETE | .../... | 프로젝트 대기 화면에서 나가면 프로젝트 참여 명단에서 해당 유저 삭제하기 |



### Request Header

```
{
 "Content-Type": "application/json"
}
```



### Request Body

```
{
 	"user_idx": INT,
 	"project_idx": INT
}
```

- 데이터 타입을 적어두었습니다. 상황에 따라 맞는 값을 보내주시면 됩니다.
- user_idx : 사용자 인덱스
- project_idx : 프로젝트 인덱스



### Response

< Success >

```javascript
{
  "status": 200,
  "success": true,
  "message": "프로젝트 참여자 목록에서 삭제 완료"
}
```

**ㅤ**

< Fail >

- 데이터 누락

```javascript
{
  "status": 400,
  "success": false,
  "message": "필요한 값이 없습니다."
}
```

- 서버 에러

```javascript
{
  "status": 500,
  "success": false,
  "message": "프로젝트 나가기 실패"
}
```

