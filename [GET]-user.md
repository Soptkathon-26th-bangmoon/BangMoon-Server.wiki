## 마이 페이지에서 유저 정보 가져오기

| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  user_name | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| user_name |  이름  | String |  


#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": { 
          "user_name ": "김방문"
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
