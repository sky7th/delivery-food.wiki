## Shop
#### 기본정보
  - 가게 상태 변경
  - 가게 소개 변경
  - 가게 로고 변경
#### 운영정보
  - 영업시간 변경
  - 휴게시간 변경
  - 휴무일 변경
#### 주문정보
  - 최소주문금액 변경
  - 배달팁 변경
#### 배달권역
  - 배달지역 변경
  - 배달지역 안내문구 변경

## Menu
#### 메뉴편집
- 메뉴그룹 추가
- 메뉴그룹 이름 및 설명 변경
- 메뉴그룹 순서 변경
- 메뉴그룹 삭제
- 메뉴 추가
  - "기본" 메뉴 옵션과 그 하위의 옵션들 함께 생성
  - 옵션 그룹 연결
- 메뉴 정보 변경
  - 메뉴 이름 변경
  - "기본" 메뉴 옵션의 옵션들 이름, 가격 변경
- 메뉴 설명 변경
- 메뉴 순서 변경
- 메뉴 품절, 숨김
- 메뉴 삭제

#### 옵션편집
- 옵션그룹 추가, 연결
- 옵션그룹 이름 변경
- 옵션그룹 순서 변경
- 옵션그룹 삭제
- 옵션 추가
- 옵션 이름, 가격 변경
- 옵션 순서 변경
- 옵션 품절
- 옵션 삭제

#### 주문안내, 원산지
- 주문안내 수정
- 원산지 수정


### /owners/shops [POST]
#### 요청
```json
{
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "businessNumber": "123123123",
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "guide": "할인행사 000 중입니다~",
  "address": {
    "buildingManagementNumber": "",
    "cityName": "",
    "countryName": "",
    "townName": "",
    "administrativeBuildingName": "",
    "zipCode": "",
    "roadName": "",
    "": "",
    "": "",
    "": "",
    "": "",
    "": "",
  }
}
```
#### 응답
```json
{
  "id": 1,
  "addressCode": "2818510200100080001000001",
  "detailedAddress": "000동 000호"
}
```

### 가게 배달 구역 수정
#### /owners/shops/1/deliveryArea [POST]
##### 요청
```json
{
  "townCodes": [
    "2818510200100080001000001",
    "2818510200100080001000002",
    "2818510200100080001000003"
  ]
}
```
##### 응답
```json
{
  "name": "000치킨",
  "status": "ACTIVE",
  "operatingTime": "00:00 ~ 00:00",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "businessNumber": "123123123",
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "guide": "할인행사 000 중입니다~",
  "addressCode": "2818510200100960021057993",
  "deliveryAreaTowns": [
    {
      "townCode": "2818510200",
      "townName": "선학동"
    },
    {
      "townCode": "2818510201",
      "townName": "연수동"
    }
  ]
}
```