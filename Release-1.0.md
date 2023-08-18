# Release 1.0
## 인증 관련 
- 카카오 계정으로 로그인하는 OAuth 기능을 추가함
- 이메일 계정으로 로그인 및 회원가입 기능 추가함
  - Access Token 으로 관리됌 
  
## 프론트엔드 관련
-  로그인 페이지 구현함
-  Todo Task 작성 페이지 구현함 
-  Todo Task 를 백엔드에 저장 전 로컬 스토리지 캐시하는 기능 추가

## 백엔드 관련
- MariaDB 를 기준으로 Task Todo의 최소한의 스키마 작성 

## 기타 
- 백엔드,데이터베이스 서버의 개발 환경을 Docker Container 환경으로 구축할 수 있도록 Makefile 작성 


# Structure

## [Infra diagram](https://miro.com/app/board/uXjVMta_jdM=/?share_link_id=262712425503)

![img](https://lh6.googleusercontent.com/OAFf-FPCZ4VMxnpH2nu9sV4zgPRtzvFVsEnU2Jg5bsVOawtQjVgNFutsksqdsqQSpC0cGbzWJRoJxhM5HchqtU9s7gqQ9V3Z0yN9B_zHDnIA4ZQ0xGQZCi69AgbnN-WBXZQVrHGgEwKKR5qGnSjGmvUidQ=s2048)



### [DB diagram](https://dbdiagram.io/d/64db8f7d02bd1c4a5ecf86f6)

![img](https://lh4.googleusercontent.com/vbjKuxYimFgK0DfHYdrxa_efz8W1pnO7jGGdJLtq2BtU15IOnmuqkwHbAbC93gcZ0eVgIRnisoAo-94vBXiI7WiNrmdU51leIcIHt3RUM-sB-sZHFgGrDqy6VljqUs4d7C-TqUCl4UTErJQCfonVkjFtFw=s2048)

| 컬럼 목적  | 기타                                                         |
| ---------- | ------------------------------------------------------------ |
| id         | task 테이블의 primary key, 다른 테이블 간 관계를 위한 연결용 (현재 미사용) |
| todo_id    | 고유한 ID로 todo task를 식별                                 |
| parents_id | 자식 task인 경우 부모 task의 ID를 포함, 부모 task인 경우 null |
| contents   | task 내용                                                    |
| status     | task 완료 상태를 나타냄                                      |
| user_email | 어떤 사용자의 todo인지를 나타냄, user 테이블의 email 컬럼 참조 |
| date       | todo 리스트를 작성한 날짜                                    |




## [API 명세서](https://docs.google.com/spreadsheets/d/1nR4OSrRyuO6QJTr0doGw4Q_MhsuL8MoZoxfh-YZq9-c/edit?usp=sharing)

### auth API:

| Method | Path            | API 용도                            |
| ------ | --------------- | ----------------------------------- |
| POST   | /api/auth/login | 일반 회원 로그인                    |
| GET    | /api/auth/kakao | 카카오 회원 로그인                  |
| POST   | /api/auth/join  | 회원가입                            |
| GET    | /api/auth/user  | 사용자 정보                         |
| GET    | /api/auth/users | 전체 사용자 정보(개발용, 삭제 예정) |

### todo task API:

| Method | Path      | 할 일                           |
| ------ | --------- | ------------------------------- |
| GET    | /api/task | 사용자 todo list 조회           |
| POST   | /api/task | 사용자 todo list 수정/삭제/추가 |
