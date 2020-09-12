## Owner
### 가입 시 필수 입력
- 닉네임(unique)
- 이메일
- 비밀번호

### 프로세스
- 가입 요청
- 가입 완료

## API

<details>
<summary>[POST] /owners/register (사장님 가입)</summary>
<div markdown="1">

##### 요청
```json
{
  "email": "String",
  "password": "String",
  "username": "String",
}
```
##### 응답
```json
{
  "id": 0,
  "email": "String",
  "username": "String",
  "emailVerified": false
}
```
</div>
</details>

<details>
<summary>[POST] /owners/login (사장님 로그인)</summary>
<div markdown="1">

##### 요청
```json
{
  "email": "String",
  "password": "String",
}
```
##### 응답
```json
{
  "accessToken": "String",
  "refreshToken": "String",
  "tokenType": "String",
  "expiryDuration": 0
}
```

</div>
</details>

<details>
<summary>[POST] /owners/refresh (사장님 토큰 재발급)</summary>
<div markdown="1">

##### 요청
```json
{
  "refreshToken": "String"
}
```
##### 응답
```json
{
  "accessToken": "String",
  "refreshToken": "String",
  "tokenType": "String",
  "expiryDuration": 0
}
```
</div>
</details>


<details>
<summary>[GET] /owners/{ownerId} (사장님 상세 조회)</summary>
<div markdown="1">

##### 응답
```json
{
  "id": 0,
  "email": "String",
  "username": "String",
}
```
</div>
</details>