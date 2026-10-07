# 여행 위시리스트 도메인

## 데이터베이스 스키마

## API 명세

### 목차

- 여행 위시리스트에 여행 코스 추가 API
- 여행 위시리스트 조회 API
- 여행 위시리스트에 추가한 장소 상세 조회 API
- 여행 위시리스트에 추가한 이벤트 상세 조회 API
- 여행 위시리스트에 추가한 여행 코스 상세 조회 API
- 여행 위시리스트에서 장소 제거 API
- 여행 위시리스트에서 이벤트 제거 API
- 여행 위시리스트에서 여행 코스 제거 API

### 여행 위시리스트에 여행 코스 보관 API
- API 명세: `POST /api/v2/member/journey-wishlist/courses`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세
  - 요청 본문
    - 코스 ID(`course_id`): Not Null

  - 처리 로직
    1. `course_id`를 통해 해당 여행 코스의 존재 여부 확인

        1-1. 요청 본문 유효성 검증 결과 실패 시 422 오류 반환 (`"INVALID_COURSE_ID"`, `"유효하지 않은 코스 ID입니다."`)

        1-2. 코스 조회 결과 존재하지 않을 시 404 오류 반환 (`"COURSE_NOT_FOUND", "존재하지 않는 코스입니다."`)  

    2. 액세스 토큰에서 회원 id 추출

    3. 현재 시간과 `type='place'`로 여행 위시리스트 엔티티 생성 `(member_id, type="place", course_id, save_datetime)`

    4. Repository에 저장

        4-1. 만약 저장 중 해당 코스가 기존에 저장된 코스와 중복인 경우 409 오류 반환 (`"COURSE_DUPLICATE", "기존에 저장된 코스와 중복됩니다."`)

  - 트랜잭션 관리
    - 엔티티 생성 및 Repository 저장은 원자적으로 처리되어야 함

### 여행 위시리스트 조회 API
- API 명세: `GET /api/v2/member/journey-wishlist`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세
  - 요청 파라미터
    - `type` (`String`: 'place', 'event', 'course' 중 하나)
    - `filterBy` (`String`: `location`(`type` = `place` 또는 `course`인 경우에만 유효), `ongoing`(`type` = `event`인 경우에만 유효))

  - 처리 로직

    0. 요청 파라미터가 유효성 검증 결과 실패 시 422 오류 반환 (`INVALID_TYPE`, `유효하지 않은 분류입니다.` `INVALID_FILTER`, `유효하지 않은 필터 조건입니다.`)

    1. 액세스 토큰에서 회원 id 추출

    2. 회원의 위시리스트 요소 테이블을 (`WHERE member_id = ???`):

        1-1. 장소 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `place`인 경우)

        1-2. 이벤트 테이블을 조인하고, 현재 시간 < `event.end_date`로 필터링 진행한 결과 반환 (`type` = `event`인 경우)

        1-3. 여행 코스 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `course`인 경우)

    3. 검색 결과가 0건일 시, 빈 리스트 반환

### 여행 위시리스트에 추가한 장소 상세 조회 API
- API 명세: `GET /api/v2/member/journey-wishlist/places/{placeId}`

- 관여 엔티티: 여행 위시리스트 요소, 여행 장소

- 구현 상세
  - 처리 로직
     1. `course_id`를 통해 해당 여행 코스의 존재 여부 확인 (없을 시 404)
     2. 액세스 토큰에서 회원 id 추출
     3. 현재 시간과 `type='place'`로 여행 위시리스트 엔티티 생성
     4. Repository에 저장

  - 트랜잭션 관리

### 여행 위시리스트에 추가한 이벤트 상세 조회 API
- API 명세: `GET /api/v2/member/journey-wishlist/events/{eventId}`

- 관여 엔티티: 여행 위시리스트 요소, 여행 이벤트

- 구현 상세
  - 처리 로직

   1. `course_id`를 통해 해당 여행 코스의 존재 여부 확인 (없을 시 404)
    2. 액세스 토큰에서 회원 id 추출
    3. 현재 시간과 `type='place'`로 여행 위시리스트 엔티티 생성
    4. Repository에 저장

  - 트랜잭션 관리

### 여행 위시리스트에 추가한 여행 코스 상세 조회 API
- API 명세: `GET /api/v2/member/journey-wishlist/courses/{courseId}`

- 관여 엔티티: 위시리스트 요소, 여행 코스

- 구현 상세
  - 처리 로직
    1. `course_id`를 통해 해당 여행 코스의 존재 여부 확인 (없을 시 404)
    2. 액세스 토큰에서 회원 id 추출
    3. 현재 시간과 `type='place'`로 여행 위시리스트 엔티티 생성
    4. Repository에 저장
  - 트랜잭션 관리

### 여행 위시리스트에서 장소 제거 API
- API 명세: `DELETE /api/v2/member/journey-wishlist/places/{placeId}`

- 관여 엔티티: 위시리스트 요소, 여행 장소

- 구현 상세
  - 처리 로직

  - 트랜잭션 관리

### 여행 위시리스트에서 이벤트 제거 API
- API 명세: `DELETE /api/v2/member/journey-wishlist/events/{eventId}`

- 관여 엔티티: 위시리스트 요소, 여행 이벤트

- 구현 상세
  - 처리 로직

  - 트랜잭션 관리

### 여행 위시리스트에서 여행 코스 제거 API
- API 명세: `DELETE /api/v2/member/journey-wishlist/courses/{courseId}`

- 관여 엔티티: 위시리스트 요소, 여행 코스

- 구현 상세
  - 처리 로직

  - 트랜잭션 관리