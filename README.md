# 영화관 사이트 백엔드

영화 조회, 좌석 예매, 후기, 공지 기능을 제공하는 영화관 사이트의 REST API입니다.

`Java 17` `Spring Boot 2.7` `Spring Security` `JWT` `MyBatis` `MySQL`

![연결된 화면](https://raw.githubusercontent.com/SoyunJu/Movie_site_Frontend/main/docs/images/ticketing.jpg)

> 이 API를 사용하는 [Movie_site_Frontend](https://github.com/SoyunJu/Movie_site_Frontend)의 예매 화면(예시 데이터)

## 구조

```mermaid
flowchart LR
    R[React] -->|JWT| F[JwtRequestFilter<br/>토큰 확인]
    F --> C[Controller]
    C --> S[Service]
    S --> M[MyBatis Mapper]
    M --> D[(MySQL)]
    L[로그인 요청] --> A[AuthenticationFilter<br/>BCrypt 비교 · 토큰 발급]
```

## 좌석 예매

```mermaid
sequenceDiagram
    actor U as 사용자
    participant A as API
    participant D as MySQL
    U->>A: 상영 날짜 조회
    A-->>U: 예매 가능한 날짜
    U->>A: 선택한 날짜의 좌석 조회
    A->>D: seat와 reservation 조인
    A-->>U: 이미 예매된 좌석
    U->>A: 좌석 예매 (JWT)
    A->>D: 예약 저장
    A->>D: 선택한 좌석 한 번에 저장
    A-->>U: 예매 완료
```

예약자 정보는 요청 본문이 아니라 토큰의 사용자 정보에서 가져옵니다.

## 주요 API

| 메서드 | 경로 | 기능 |
|---|---|---|
| `POST` | `/login` | 로그인, 토큰 발급 |
| `POST` | `/api/regist` | 회원가입 |
| `GET` | `/api/mainpage` | 메인 화면 영화와 공지 |
| `GET` | `/moviedetail/{movieIdx}` | 영화 상세와 한줄평 |
| `GET` | `/api/reservationdate/{movieIdx}` | 예매 가능한 날짜 |
| `GET` | `/api/reservedseat/{reservationDate}` | 예매된 좌석 |
| `POST` | `/api/reservation/` | 예매 |
| `GET` | `/api/checkreservationlist/` | 내 예매 목록 |
| `GET` · `POST` · `PUT` · `DELETE` | `/movie/review/...` | 후기 조회·작성·수정·삭제 |
| `POST` | `/api/admin/insertmovie` | 영화와 포스터 등록 |

후기 작성 경로는 `/api/movie/review/write/`입니다.

## 테이블

`users` `movie` `can_reservation_date` `reservation` `seat` `comments` `review` `announcement`

## 실행

1. MySQL에 `movie` 데이터베이스와 위 테이블을 만듭니다. 컬럼은 `src/main/resources/mapper`의 쿼리를 참고합니다.
2. `src/main/resources/application.properties`의 접속 정보, 업로드 경로, `token.secret`을 수정합니다.
3. `./gradlew bootRun`을 실행합니다.

`build.gradle`이 Spring Boot 스냅샷 버전(`2.7.8-SNAPSHOT`)을 가리킵니다. 받을 수 없으면 정식 버전으로 바꿔야 합니다.
Docker로 실행하는 구성은 [movie-docker-react](https://github.com/SoyunJu/movie-docker-react)에 있습니다.
