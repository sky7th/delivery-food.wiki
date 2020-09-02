## Member
### 가입 시 필수 입력
- 이메일(unique)
- 닉네임(unique)
- 비밀번호

### 프로세스
- 가입 요청
- 이메일 인증 메일 발송
- 이메일 인증 완료
- 가입 완료

### 예외사항
- 이메일 발송이 제대로 되지 않았을 경우
  - 언제든지 재전송 요청이 가능해야 한다.
  - 그렇다면 재전송 요청을 어디서, 어떻게 해야 할까?
    1. 로그인 할 때 인증이 안되어 있으면 바로 막는 경우: 아이디와 비밀번호를 인증하는 로직을 메일 재전송 부분에도 추가해야 하나?
    2. 이메일 인증 전 상태로 임시로 인증해주는 경우: 임시로 인증된 사용자 정보로 메일을 재전송한다.
  - a번 방법을 사용하기로 했다. 유저가 회원가입 후 이메일 인증을 하기 전에 로그인을 할 경우 500 에러가 뜨면서 클라이언트 쪽에서 "재전송" or "취소" 버튼 2개로 유도하면 될 것 같다. "재전송"을 누르면 form에 입력되어 있는 id와 password를 사용하여 재전송을 위한 요청을 보낸다.
- 유저 정보 저장 후 메일 발송 중에 에러 발생 시
  - 메일은 재발송 요청을 하면 되므로 유저 정보는 저장된 상태를 유지해야 한다.
  - 하지만 메일 발송 도중 예외가 발생하면 한 트랜잭션으로 묶었기 때문에 저장된 유저 정보까지 Rollback 된다. 
  - 그리고 동기식으로 진행하게 되면 메일 발송 완료까지 가입 요청에 대한 응답이 늦어진다.
  - 위의 문제점들을 방지하기 위해 @Async을 추가한다.
  - @Async를 사용한 메서드는 기존 스레드와 분리되게 된다. 비동기로 동작하기 때문에 메일 발송 메서드에서 블록 되더라도 가입에 대한 응답 대기는 사라지게 되고 스레드가 다르기 때문에 트랜잭션도 자연스럽게 분리가 된다.


## API

### 회원 주소 리스트 조회
#### /members/address [GET]
##### 응답
```json
{
  "memberAddresses": [
    {
      "id": 2,
      "address": {
        "buildingManagementNumber": "2818510200103400000086259",
        "cityName": "인천광역시",
        "countryName": "연수구",
        "townName": "선학동",
        "administrativeBuildingName": "선학동",
        "zipCode": "21938",
        "roadName": "선학로",
        "buildingDetailName": "6동",
        "buildingNameForCountry": "대진아파트",
        "buildingCenterPointX": 929102.580083,
        "buildingCenterPointY": 1936176.614063
      },
      "detailedAddress": "000동 101호"
    },
    {
      "id": 3,
      "address": {
        "buildingManagementNumber": "2818510200103400000106564",
        "cityName": "인천광역시",
        "countryName": "연수구",
        "townName": "선학동",
        "administrativeBuildingName": "선학동",
        "zipCode": "21938",
        "roadName": "선학로",
        "buildingDetailName": "7동",
        "buildingNameForCountry": "대진아파트",
        "buildingCenterPointX": 929110.821364,
        "buildingCenterPointY": 1936206.192952
      },
      "detailedAddress": "001동 201호"
    }
  ]
}
```

### 회원 상세 조회
#### /members/address/1 [GET]
##### 응답
```json
{
  "id": 1,
  "email": "xoghk0523@gmail.com",
  "username": "태화",
  "emailVerified": true,
  "imageUrl": null,
  "memberAddressResponseDtos":[
    {
      "id": 1,
      "addressCode": "2818510200100080001000001",
      "detailedAddress": "000동 001호"
    }
  ]
}
```

### 회원 주소 등록
#### /members/address [POST]
##### 요청
```json
{
  "addressCode": "2818510200103400000086259",
  "detailedAddress": "000동 000호"
}
```
##### 응답
```json
{
  "id": 1,
  "addressCode": "2818510200103400000086259",
  "detailedAddress": "000동 000호"
}
```

### 회원 주소 수정
#### /members/address/1 [PUT]
##### 요청
```json
{
  "addressCode": "2818510200103400000086259",
  "detailedAddress": "000동 001호"
}
```
##### 응답
```json
{
  "id": 1,
  "addressCode": "2818510200103400000086259",
  "detailedAddress": "000동 001호"
}
```

## Owner
### 가입 시 필수 입력
- 닉네임(unique)
- 이메일
- 비밀번호

### 프로세스
- 가입 요청
- 가입 완료