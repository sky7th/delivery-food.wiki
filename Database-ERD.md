#### 유저를 Member, Owner, Rider 각각 테이블로 나눈 이유
- 테이블을 디자인 할 때 고려해야 할 사항은 테이블이 접근할 수 있는 항목과 테이블이 얼마나 비슷한지가 아니라, 테이블이 접근할 수 있는 항목과 사용자 권한 자체가 비슷한지를 고려해야 한다.
- 공급자가 다른 두 속성과 다른 속성을 가진 다른 유형의 개체 인 경우 공급자는 자체 테이블에 속할 수 있다.
- https://stackoverflow.com/questions/8479252/database-design-3-types-of-users-separate-or-one-table