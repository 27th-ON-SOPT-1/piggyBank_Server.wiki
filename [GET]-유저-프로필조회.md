# 유저 프로필조회

메소드 | 경로 | 설명
-- | -- | --
GET | /users/:id/profile | 유저 프로필 조회

## RequestHeader

```jsx
Content-Type: application/json
```
## RequestQuery

key | 설명 | 타입 | 비고
-- | -- | -- | --
id | 유저 인덱스 | number | params

## Response 

### body
key | 설명 | 타입
-- | -- | -- 
id | 유저 인덱스  | number 
username | 유저 이름 | String
profilePictureUrl | 유저 프로필 이미지 주소 | String 


### Success

```json
{
    "status": 200,
    "success": true,
    "message": "프로필 기본정보 조회 성공",
    "data": {
        "id": 2,
        "username": "수지",
        "profilePictureUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607151684074.jpeg"
    }
}
```




