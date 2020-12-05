# 추천 상품 조회

메소드 | 경로 | 설명
-- | -- | --
GET | /products/ | 추천상품 조회

## RequestHeader

```jsx
Content-Type: application/json
```
## RequestQuery

key | 설명 | 타입 | 비고
-- | -- | -- | --
id | 상품 인덱스 | number | params

## Response 

### body
key | 설명 | 타입
-- | -- | -- 
data | 결과데이터  | Array 
id | 상품 인덱스 | number 
productName | 상품 이름 | String
subtitle | 상품 서브타이틀 | String
productImageUrl | 상품 이미지 주소 | String 


### Success

```json
{
    "status": 200,
    "success": true,
    "message": "모든 상품 조회 성공",
    "data": [
        {
            "id": 1,
            "productName": "티끌모아 태산!",
            "subtitle": "잔돈, 이제 쓰지 말고 모아봐요",
            "productImageUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607151002883.png"
        },
        {
            "id": 2,
            "productName": "왼쪽 상품",
            "subtitle": "왼쪽 상품의 디테일",
            "productImageUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607155291795.png"
        },
        {
            "id": 4,
            "productName": "오른쪽 상품",
            "subtitle": "오른쪽 상품의 디테일",
            "productImageUrl": "https://sopt-27-wooyeong.s3.ap-northeast-2.amazonaws.com/images/piggybank/1607155367489.jpeg"
        }
    ]
}
```




