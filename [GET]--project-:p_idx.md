## 상세 페이지에서 프로젝트 상세 설명 정보 가져오기

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |   /project/:p_idx | 

### 요청 쿼리

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_idx|  프로젝트 인덱스 | INT |  

### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_poster_img |  포스터 이미지  | String |  
| p_genre | 장르  | String |  
| p_name |  작품 이름  | String |  
| p_funding_money |  펀딩 금액  | INT |  
| p_total_money |  모인 금액  | INT |  
| p_goal_money |  목표 금액  | INT |  
| p_remain_date |  남은 시간  | String |  
| p_sponsors |  후원자  | INT |  
| p_funding_des |  펀딩 설명  | String |  
| p_information |  프로젝트 소개  | String |  
| p_story |  줄거리  | String |  
| p_group_img |  등장인물  | String |  

#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": {
         "p_poster_img" : "https//fdghzklnlvkdmvld",
         "p_genre" : "연극",
         "p_name" : "죽여주는 이야기",
         "p_funding_money" : "3000",
         "p_gogla_money" : "32423402200",
         "p_total_money" : "324234000",
         "p_remain_date" : "42",
         "p_sponsors" : "77",
         "p_funding_des" : "ㅇ어저ㅣㅏ러ㅣ지롼",
         "p_gep_information" : "재밌어요오오",
         "p_story" : "으아아아아아",
         "p_group_img" : "http:s/dfkdlkzjl"
     }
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
