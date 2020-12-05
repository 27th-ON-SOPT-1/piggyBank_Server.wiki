# [GET] 유저 자산조회

메소드 | 경로 | 짧은 설명
-- | -- | --
GET | /users/:id | 유저 자산 조회 

### 요청헤더

```jsx
Content-Type: application/json
```
### 요청쿼리

key | 설명 | 타입 | 비고
-- | -- | -- | --
id | 유저 인덱스 | number | params

### **성공**

```json
{
    "status": 200,
    "success": true,
    "message": "프로필 기본정보 조회 성공",
    "data": {
        "id": 2,
        "username": "수지",
        "profilePictureUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607151684074.jpeg",
        "Banks": [
            {
                "bankName": "국민은행",
                "balance": 20000
            },
            {
                "bankName": "농협은행",
                "balance": 20000
            },
            {
                "bankName": "카카오뱅크",
                "balance": -20000
            }
        ]
    }
}
```




