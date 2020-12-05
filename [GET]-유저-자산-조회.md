# 유저 자산조회

메소드 | 경로 | 설명
-- | -- | --
GET | /users/:id | 유저 자산 조회 

## RequestHeader

```jsx
Content-Type: application/json
```
## RequestQuery

key | 설명 | 타입 | 비고
-- | -- | -- | --
id | 유저 인덱스 | number | params

## Response 
### Success

```json
{
    "status": 200,
    "success": true,
    "message": "자산 조회 성공",
    "data": {
        "id": 1,
        "username": "수지",
        "profilePictureUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607151684074.jpeg",
        "Banks": [
            {
                "bankName": "국민은행",
                "balance": -20000
            },
            {
                "bankName": "농협은행",
                "balance": -20000
            },
            {
                "bankName": "카카오뱅크",
                "balance": 20000
            },
            {
                "bankName": "기업은행",
                "balance": -20000
            },
            {
                "bankName": "우리은행",
                "balance": 20000
            },
            {
                "bankName": "신한은행",
                "balance": 20000
            },
            {
                "bankName": "어떤은행",
                "balance": 20000
            }
        ]
    }
}
```




