## 마이페이지에서 완료된 프로젝트 정보 가져오기
| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /user/complete | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_completed_img |  완료  | String |  
| p_name |  이름  | String |  
| p_genre |  장르  | String |  
| p_rate |  나이제한  | INT |
| p_times |  상영시간  | INT |

#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": [
        {
            "p_completed_img": "https//fdghzklnlvkdmvld",
            "p_name": "aaa",
            "p_genre": "연극",
            "p_rate": 15,
            "p_times": 120
        },
        {
            "p_completed_img": "https//vdsxcvkdmvld",
            "p_name": "jjj",
            "p_genre": "영화",
            "p_rate": 12,
            "p_times": 240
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
