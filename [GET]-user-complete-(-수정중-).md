## 마이페이지에서 완료된 프로젝트 정보 가져오기
| 메소드 | 경로   | 
| ------ | ------ | 
| GET   |  /user/complete | 



### 응답 바디

| 속성명 | 설명   | 타입 |
| ------ | ------ | ------ |
| p_complete |  완료  | INT |  

#### 성공
```json
{
    "status": 200,
    "message": "success",
    "data": [
         { "p_complete": 0},
         { "p_complete": 0},
         { "p_complete": 0}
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
