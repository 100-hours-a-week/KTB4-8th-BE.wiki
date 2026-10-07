# 여행 위시리스트 도메인

## 데이터베이스 스키마

## API 명세

### 목차

- 보관함에 코스 보관 API
- 보관함 조회 API
- 보관한 장소 상세 조회 API
- 보관한 이벤트 상세 조회 API
- 보관한 코스 상세 조회 API
- 보관한 장소 보관함에서 제거 API
- 보관한 이벤트 보관함에서 제거 API
- 보관한 코스 보관함에서 제거 API

### 보관함에 코스 보관 API
- API 명세: `POST /api/v2/member/saved-journey/courses`

- 관여 엔티티: 여행 위시리스트

- 구현 상세
  - 요청 본문
    - 코스 ID(`course_id`)

  - 처리 로직
    1. `course_id`를 통해 해당 여행 코스의 존재 여부 확인 (없을 시 404)
    2. 액세스 토큰에서 회원 id 추출
    3. 현재 시간과 `type='place'`로 여행 위시리스트 엔티티 생성
    4. Repository에 저장

  - 트랜잭션 관리
    - 엔티티 생성 및 Repository 저장은 원자적으로 처리되어야 함

### 보관함 조회 API
- API 명세: `GET /api/v2/member/saved-journey`
- 구현 상세:
  - 요청 파라미터:
    - type
    - 

### 보관한 장소 상세 조회 API
- API 명세: `GET /api/v2/member/saved-journey/places/{placeId}`

### 보관한 이벤트 상세 조회 API
- API 명세: `GET /api/v2/member/saved-journey/events/{eventId}`

### 보관한 코스 상세 조회 API
- API 명세: `GET /api/v2/member/saved-journey/courses/{courseId}`

### 보관한 장소 보관함에서 제거 API
- API 명세: `DELETE /api/v2/member/saved-journey/places/{placeId}`

### 보관한 이벤트 보관함에서 제거 API
- API 명세: `DELETE /api/v2/member/saved-journey/events/{eventId}`

### 보관한 코스 보관함에서 제거 API
- API 명세: `DELETE /api/v2/member/saved-journey/courses/{courseId}`