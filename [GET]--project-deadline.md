## 메인 화면에서 마감임박 프로젝트 이미지 정보 주기

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |   /project/deadline | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_poster_img |  포스터 이미지  | String |  


#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": [
         { "p_poster_img": "https:gjsdgihddflskdjmlsd"},
         { "p_poster_img": "https:gjsdgihddflskdjmlsd"},
         { "p_poster_img": "https:gjsdgihddflskdjmlsd"}
    ]
}
```
#### 실패

* INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "false"
}
```
------
