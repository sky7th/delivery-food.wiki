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


## API

<details>
<summary>[POST] /owners/shops/apply (가게 입점 신청)</summary>
<div markdown="1">

##### 요청
```json
{
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "businessNumber": "123123123",
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "telNumber": "032-0000-0000",
  "addressCode": "2818510200100310003000001"
}
```
##### 응답
```json
{
  "id": "1",
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "status": "NOT_APPROVAL",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "businessNumber": "123123123",
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "telNumber": "032-0000-0000",
  "address": null
}
```
</div>
</details>


<details>
<summary>[GET] /owners/shops (가게 리스트 조회)</summary>
<div markdown="1">

##### 응답
```json
{
  "shops": [
    {
      "id": 0,
      "name": "000치킨",
      "operatingTime": "00:00 ~ 00:00",
      "status": "NOT_APPROVAL",
      "deliveryType": "DELIVERABLE",
      "minOrderAmount": 10000,
      "introduction": "000치킨입니다~ 마싯닭이말입니닭",
      "telNumber": "032-0000-0000"
    }
  ]
}
```
</div>
</details>

<details>
<summary>[GET] /owners/shops/{shopId} (가게 상세 조회)</summary>
<div markdown="1">

##### 응답
```json
{
  "id": 0,
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "status": "NOT_APPROVAL",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "businessNumber": "123123123",
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "telNumber": "032-0000-0000",
  "address": {
        "buildingManagementNumber": "String",
        "cityName": "String",
        "countryName": "String",
        "townName": "String",
        "administrativeBuildingName": "String",
        "zipCode": "String",
        "roadName": "String",
        "buildingDetailName": "String",
        "buildingNameForCountry": "String",
        "buildingCenterPointX": 0.00,
        "buildingCenterPointY": 0.00
      }
}
```
</div>
</details>


<details>
<summary>[PATCH] /owners/shops/{shopId}/open (가게 오픈)</summary>
<div markdown="1">

##### 응답
```json
{
  "id": 0,
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "status": "ACTIVE",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "telNumber": "032-0000-0000"
}
```

</div>
</details>


<details>
<summary>[PATCH] /owners/shops/{shopId}/close (가게 닫기)</summary>
<div markdown="1">

##### 응답
```json
{
  "id": 0,
  "name": "000치킨",
  "operatingTime": "00:00 ~ 00:00",
  "status": "IN_ACTIVE",
  "deliveryType": "DELIVERABLE",
  "minOrderAmount": 10000,
  "introduction": "000치킨입니다~ 마싯닭이말입니닭",
  "telNumber": "032-0000-0000"
}
```

</div>
</details>


<details>
<summary>[DELETE] /owners/shops/{shopId} (가게 삭제)</summary>
<div markdown="1">

##### 응답
```json
  상태 코드: 200
```
</div>
</details>


<details>
<summary>[POST] /owners/shops/{shopId}/deliveryTown (가게 배달 구역 수정)</summary>
<div markdown="1">

##### 요청
```json
{
  "shopDeliveryTowns": [
    {
      "townCode": "String",
      "townName": "String"
    },
    {
      "townCode": "String",
      "townName": "String"
    }
  ]
}
```
##### 응답
```json
{
  "shopDeliveryTowns": [
    {
      "townCode": "String",
      "townName": "String"
    },
    {
      "townCode": "String",
      "townName": "String"
    }
  ]
}
```
</div>
</details>


<details>
<summary>[POST] /owners/shops/{shopId}/menu-groups (가게 메뉴 그룹 추가)</summary>
<div markdown="1">

##### 요청
```json
{
  "name": "String",
  "description": "String"
}
```
##### 응답
```json
{
  "id": 0,
  "shopId": 0,
  "name": "String",
  "description": "String",
  "representative": true,
  "priority": 0,
  "status": "INACTIVE",
  "menus": []
}
```
</div>
</details>


<details>
<summary>[PUT] /owners/shops/{shopId}/menu-groups/{menuGroupId} (가게 메뉴 그룹 수정)</summary>
<div markdown="1">

##### 요청
```json
{
  "name": "String",
  "description": "String"
}
```
##### 응답
```json
{
  "id": 0,
  "shopId": 0,
  "name": "String",
  "description": "String",
  "representative": true,
  "priority": 0,
  "status": "INACTIVE",
  "menus": []
}
```
</div>
</details>



<details>
<summary>[DELETE] /owners/shops/{shopId}/menu-groups/{menuGroupId} (가게 메뉴 그룹 삭제)</summary>
<div markdown="1">

##### 응답
```json
  상태 코드: 200
```
</div>
</details>



<details>
<summary>[POST] /owners/shops/{shopId}/menu-groups/{menuGroupId}/menus (가게 메뉴 추가)</summary>
<div markdown="1">

##### 요청
```json
{
  "name": "String",
  "description": "String",
  "basicOptions": [
    {
      "name": "String",
      "price": 0
    }
  ],
}
```
##### 응답
```json
{
  "id": 0,
  "menuGroupId": 0,
  "name": "String",
  "description": "String",
  "representative": true,
  "priority": 0,
  "status": "INACTIVE",
  "optionGroups": [
    {
      "id": 0,
      "name": "String",
      "basic": true,
      "selectable": true,
      "priority": 0,
      "status": "INACTIVE",
      "options": [
        {
          "id": 0,
          "optionGroupId": 0,
          "name": "String",
          "price": 0
        }
      ],
    }
  ]
}
```
</div>
</details>



<details>
<summary>[PUT] /owners/shops/{shopId}/menus/{menuId} (가게 메뉴 수정)</summary>
<div markdown="1">

##### 요청
```json
{
  "name": "String",
  "description": "String",
  "basicOptions": [
    {
      "name": "String",
      "price": 0
    }
  ],
}
```
##### 응답
```json
{
  "id": 0,
  "menuGroupId": 0,
  "name": "String",
  "description": "String",
  "representative": true,
  "priority": 0,
  "status": "INACTIVE",
  "optionGroups": [
    {
      "id": 0,
      "name": "String",
      "basic": true,
      "selectable": true,
      "priority": 0,
      "status": "INACTIVE",
      "options": [
        {
          "id": 0,
          "optionGroupId": 0,
          "name": "String",
          "price": 0
        }
      ],
    }
  ]
}
```
</div>
</details>
