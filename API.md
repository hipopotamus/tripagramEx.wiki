## API 문서 경로
[tripagramEx/src/main/resources/static/docs/index.html](https://github.com/hipopotamus/tripagramEx/blob/develope/tripagramEx/src/main/resources/static/docs/index.html)   
(index.html 파일 다운로드하여 확인 가능)

<br/>

## API 개요

### Account
|Name           |HTTP Method|url                           |구현 |비고    |
|:--------------|:----------|:-----------------------------|:---:|:------|
|로그인           |POST       |/login                        |O    |       |
|회원 생성        |POST       |/accounts                      |     |       |
|회원 수정        |POST       |/accounts/modify               |     |       |
|회원 삭제        |DELETE     |/accounts                      |     |       |
|회원 조회        |GET        |/accounts/{accountId}          |     |       |
|로그인 회원 조회   |GET        |/accounts/login                |     |       |
|팔로우 회원 조회   |GET        |/accounts/follow/{accountId}   |     |팔로우 또는 팔로워 조회, <br/> 최신 게시물 5개 함께 조회|
|임시 비밀번호 발급  |POST      |/accounts/tempPassword/email   |     |       |
|구글 로그인       |GET       |/oauth2/authorization/google   |O    |       |

<br/>  

### Follow
|Name         |HTTP Method|url                           |구현 |비고   |
|:------------|:----------|:-----------------------------|:---|:-----|
|팔로우         |POST      |/follows/{accountId}           |    |      |
|팔로우 여부 조회 |GET       |/follows/{accountId}           |    |      |

<br/>  

### Board
|Name           |HTTP Method|url                          |구현 |비고   |
|:--------------|:----------|:----------------------------|:---|:-----|
|게시물 생성       |POST       |/boards                      |    |      |
|게시물 수정       |POST       |/boards/{boardId}            |    |      |
|게시물 삭제       |DELETE     |/boards/{boardId}            |    |      |
|게시물 단일 조회   |GET        |/boards/{boardId}            |    |      |
|게시물 조회       |GET        |/boards                      |    |      |
|회원의 게시물 조회  |GET        |/boards/account/{accountId}  |    |      |
|좋아요한 게시물 조회 |GET       |/boards/like/{accountId}     |     |     |

<br/>

### Comment
|Name           |HTTP Method|url                           |구현 |비고   |
|:--------------|:----------|:-----------------------------|:---|:-----|
|댓글 생성        |POST       |/comments                     |    |      |
|댓글 수정        |POST       |/comments/{commentId}         |    |      |
|댓글 삭제        |DELETE     |/comments/{commentId}         |    |      |
|게시물 댓글 조회   |GET        |/comments/board/{boardId}     |    |      |

<br/>

### Likes
|Name           |HTTP Method|url                           |구현 |비고   |
|:--------------|:----------|:-----------------------------|:---|:-----|
|좋아요           |POST       |/likes/{boardId}              |    |      |
|좋아요 조회       |GET        |/lies/{boardId}               |    |      |

<br/>

### file
|Name           |HTTP Method|url                           |구현 |비고   |
|:--------------|:----------|:-----------------------------|:---|:-----|
|파일 저장        |POST       |/image-files                  |    |      |