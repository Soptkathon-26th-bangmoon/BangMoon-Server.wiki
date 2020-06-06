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
            "p_completed_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2",
            "p_name": "괜찮냐",
            "p_genre": "연극",
            "p_rate": "19세 이상",
            "p_times": "95"
        },
        {
            "p_completed_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2",
            "p_name": "괜찮냐",
            "p_genre": "연극",
            "p_rate": "19세 이상",
            "p_times": "95"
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
