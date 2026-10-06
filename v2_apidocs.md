# v2 API 명세서

## 목록

| API 이름 | 엔드포인트 주소 |
| --- | --- |
| 보관함에 코스 보관 API | `POST /api/v2/member/saved-journey/courses` |
| 보관함 조회 API | `GET /api/v2/member/saved-journey` |
| 보관한 장소 상세 조회 API | `GET /api/v2/member/saved-journey/places/{placeId}` |
| 보관한 이벤트 상세 조회 API | `GET /api/v2/member/saved-journey/events/{eventId}` |
| 보관한 코스 상세 조회 API | `GET /api/v2/member/saved-journey/courses/{courseId}` |
| 보관한 장소 보관함에서 제거 API | `DELETE /api/v2/member/saved-journey/places/{placeId}` |
| 보관한 이벤트 보관함에서 제거 API | `DELETE /api/v2/member/saved-journey/events/{eventId}` |
| 보관한 코스 보관함에서 제거 API | `DELETE /api/v2/member/saved-journey/courses/{courseId}` |
| 유튜브 연동 API | `POST /api/v2/member/external-connections/youtube` |
| 유튜브 연동 정보 조회 API | `GET /api/v2/member/external-connections/youtube` |
| 유튜브 연동 해제 API | `DELETE /api/v2/member/external-connections/youtube` |
| 연결된 서비스 조회 API | `GET /api/v2/member/external-connections` |