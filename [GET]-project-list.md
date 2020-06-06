## 메인 화면에서 프로젝트 목록 가져오기

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |   /project/list | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_poster_img |  포스터 이미지  | String |  
| p_name |  이름  | String |  
| p_genre |  장르  | String |  
| p_date |  날짜  | INT |  
| p_funding_money |  펀딩금액  | INT |
| p_total_money |  모인금액  | INT |  
| p_goal_money |  목표금액  | INT |
| p_rate |  나이제한  | INT |
| p_times |  상영시간  | INT |


#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": [
        {
            "p_poster_img": "https//fdghzklnlvkdmvld",
            "p_name": "aaa",
            "p_genre": "연극",
            "p_date": 14,
            "p_funding_money": 1000,
            "p_total_money": 100000,
            "p_goal_money": 300000,
            "p_rate": 15,
            "p_times": 120

        },
        {
            "p_poster_img": "https//fffdsfvkdmvld",
            "p_name": "ggg",
            "p_genre": "영화",
            "p_date": 23,
            "p_funding_money": 3000,
            "p_total_money": 160000,
            "p_goal_money": 400000,
            "p_rate": 12,
            "p_times": 150
        }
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
