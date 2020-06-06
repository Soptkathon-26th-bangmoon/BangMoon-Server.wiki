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
    "data": [
        {
            "p_poster_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2",
            "p_genre": "연극",
            "p_name": "괜찮냐",
            "p_funding_money": 4500,
            "p_total_money": 594000,
            "p_date": 28,
            "p_sponsors": 132,
            "p_funding_des": "창단 20주년을 맞이한 극단 고리의 대표작",
            "p_information": "7년 만에 돌아온 연극 <괜찮냐>",
            "p_story": "한적한 티 없이 맑은 시골망르이다. 숙이라는 동남아 이주 여성이 과거 집안의 화재로 남편과 자녀 둘을 잃고 만다. 그 충격에 두 눈을 잃고 실어증까지 온 그녀는 옆 동네 청년에 의해 마을에서 다시 적응을 하는데 이주 여성이라는 것 하나로 동네 사람들에게 궂은 일들을 겪는데....",
            "p_group_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2"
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
