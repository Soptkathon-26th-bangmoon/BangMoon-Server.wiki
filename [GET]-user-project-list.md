## 마이 페이지에서 진행중인 프로젝트 정보 가져오기

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /user/project/list | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_poster_img |  포스터 이미지  | String |  
| p_name |  이름  | String |  
| p_genre |  장르  | String |  
| p_date |  날짜  | String |  
| p_money |  모인금액  | INT |  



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
