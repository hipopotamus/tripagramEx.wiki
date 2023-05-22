# API 명세
### 목차
[1. Account](#account)

--------

### Account

|Name         |HTTP Method|url                           |구현|비고   |
|--------------|----------|------------------------------|---|------|
|로그인          |POST      |/login                        |   |      |
|회원 생성       |POST      |/accounts                      |   |      |
|회원 수정       |POST      |/accounts/modify               |   |      |
|회원 삭제       |DELETE    |/accounts                      |   |      |
|회원 조회       |GET       |/accounts/{accountId}          |   |      |
|로그인 회원 조회  |GET       |/accounts/login                |   |      |
|팔로우 회원 조회  |GET       |/accounts/follow/{accountId}   |   |팔로우 또는 팔로워 조회, 최신 게시물 5개 함께 조회|
|임시 비밀번호 발급 |POST     |/accounts/tempPassword/email   |   |      |
|구글 로그인      |GET       |/oauth2/authorization/google  |   |      |



### Follow

### Board

### Comment

### Likes

### file