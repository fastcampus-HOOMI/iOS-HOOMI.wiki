# Login Page
### 🐈 일반 로그인
 - c ⇢ s: *userID(email)* / 패스워드
 - s ⇢ c : response (회원 여부)

### 🐈 소셜 로그인
 - c ⇢ s: token
 - s ⇢ c : response (로그인 성공 여부)

# Signup Page
 - c ⇢ s : *userName(email)* / *이름(firstName, lastName)* / 패스워드
 - s ⇢ c : token (회원 여부 판별)
 - 회원이 아닐 경우 main // 회원일 경우 login page

# Main Page
 - c ⇢ s : 인기 글
 - s ⇢ c : 인기 글

# Detail Page
###  🐙 로드 시
 - s ⇢ c: 해당 이력서 key / Form 테마 / 이력서 상세 내역 데이터

# Write Page
### 🐙 다 쓰고 저장 누를 때
 - c ⇢ s: 해당 이력서 key / Form 테마 / 이력서 상세 내역 데이터

# Eidt Page
### 🐙 로드 시
 - s ⇢ c : 해당 이력서 key / Form 테마 / 이력서 상세 내역 데이터 

### 🐙 수정 후, 저장
 - c ⇢ s :  해당 이력서 key / Form 테마 / 수정된 이력서 상세 내역 데이터

* 현재 수정 시, 테마는 변경하지 못함

### 🌵 Form
 - Form 테마 키
 - ex 사진 테마 : 1 / 사진 테마 2 : 2 / 그래픽 테마 : 3

# My Page
(작성중)


****

#### 변경사항
2016.7.11
* c ⇢ s
  - userName : email
  - 이름 -> firstName, lastName