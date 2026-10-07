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

- 구현 상세

  - 요청 본문
    - 코스 ID

  - 처리 로직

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