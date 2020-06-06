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
        {
            "p_poster_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2"
        },
        {
            "p_poster_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2"
        },
        {
            "p_poster_img": "https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Ff39c0d84-318b-462b-8563-5ed968a04ac6%2F3000003983.jpg?table=block&id=1d728c44-9792-454d-81b5-fb98057a99cc&width=1160&cache=v2"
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
