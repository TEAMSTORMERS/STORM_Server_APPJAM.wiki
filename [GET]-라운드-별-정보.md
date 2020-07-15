## [GET] 라운드 별 정보


<br>
<br>

| 메소드 | 경로             | 설명                |
| ------ | ---------------- | ------------------- |
| GET    | round/roundFinalInfo/:project_idx | 최종 라운드 별 정보 |

<br>
<br>

### Request Query

| key          | 설명                 | 타입 | 비고     |
| ------------ | -------------------- | ---- | -------- |
| :project_idx | 해당 프로젝트 인덱스 | INT  | NOT NULL |

<br>
<br>

## Response

<br>

### < Success >

```json
{
    "status": 200,
    "success": true,
    "message": "최종 정리 뷰 라운드 별 모든 정보 받아오기 성공.",
    "data": [
        {
            "round_number": 1,
            "round_purpose": "이번 라운드 목표는 ~에요!",
            "round_time": 10,
            "round_participant": [
               { 
                  "user_name": "조충범",
                  "user_img": "http://~"
               },
               { 
                  "user_name": "세영",
                  "user_img": "http://~"
               },
               { 
                  "user_name": "현지",
                  "user_img": "http://~"
               }
            ]
        },
        {
            "round_number": 2,
            "round_purpose": "이번 라운드 목표는 ~에요!",
            "round_time": 15,
            "round_participant": [
               { 
                  "user_name": "조충범2",
                  "user_img": "http://~"
               },
               { 
                  "user_name": "세영2",
                  "user_img": "http://~"
               },
               { 
                  "user_name": "현지2",
                  "user_img": "http://~"
               }
            ]
        }
    ]
}
```

+ round_number: 라운드 넘버
+ round_purpose: 라운드 목적
+  round_time: 라운드 소요시간
+ round_participant: 라운드 참여 유저
+ user_name: 참여한 유저 이름
+ user_img: 참여한 유저 이미지

#### ㅤ

<br>
<br>

### < Fail >

<br>

1. 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "라운드 별 정보를 가져오는데에 실패했습니다."
}
```



### ㅤ

### ㅤ