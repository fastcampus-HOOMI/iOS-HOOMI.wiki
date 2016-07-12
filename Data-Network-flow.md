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
 - c ⇢ s : 인기 글 (해당 이력서 key)
 - s ⇢ c : 인기 글 (해당 이력서 key)

***

# Detail Page
###  🐙 로드 시
 - c ⇢ s : 해당 이력서 key
 - s ⇢ c: Form 테마 number / 이력서 상세 내역 데이터

※ 이력서 상세 내역 데이터
 - 🌵 Form 참고 (테마마다 데이터 다름)


```
* c ⇢ s
{
   // 이력서 고유 값이 있는지 유저 내부 안에 이력서 고유 값이 있는지
   // 후자면 유저 값 같이 넘겨줘야함
   "resumeKey" : 1
}


* s ⇢ c

{
  "theme": "1",
  "total": 2,
  "1": {
    "img": "",
    "text": "",
  },
  "2": {
    "img": "",
    "text": "",  
  }
}
```


# Write Page
### 🐙 다 쓰고 저장 누를 때
 - c ⇢ s: 해당 이력서 key / Form 테마 / 이력서 상세 내역 데이터

## 
```
* c ⇢ s

{
  **이력서 키가 추가될 듯
  "theme": "1",
  "total": 2,
  "1": {
    "img": "",
    "text": "",
  },
  "2": {
    "img": "",
    "text": "",  
  }
}
```


# Eidt Page
### 🐙 로드 시
 - s ⇢ c : 해당 이력서 key / Form 테마 / 이력서 상세 내역 데이터 

### 🐙 수정 후, 저장
 - c ⇢ s :  해당 이력서 key / Form 테마 / 수정된 이력서 상세 내역 데이터

* 현재 수정 시, 테마는 변경하지 못함

## 🌵 Form
 - Form 테마 키
 - 테마 : 1
    - 컨텐츠 구성) 이미지 / 텍스트


***


# My Page
(작성중)


****
****


#### 변경사항
2016.7.12
* Detail, Write Page 관련
 - 데이터 네트워크 사항 서버/클라이언트 목업 형태 교류

2016.7.11
* c ⇢ s
  - userName : email
  - 이름 -> firstName, lastName