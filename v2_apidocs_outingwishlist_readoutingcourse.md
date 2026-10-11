# API 명세 - 여행 위시리스트에 추가한 여행 코스 상세 조회 API

## 요청

### HTTP 요청

```http
GET /api/v2/member/outing-wishlist/outing-courses/{outingCourseId}
```

### 매개변수

이 메소드는 요청 파라미터를 따로 필요로 하지 않습니다.

### 경로 변수

| 필드명 | 설명 |
| --- | --- |
| `outingCourseId` | 조회할 여행 코스의 ID입니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

요청에 성공할 경우 이 메소드는 다음과 같은 구조의 응답을 반환합니다.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "course_id": Integer,
  "name": String,
  "duration_hours": Integer,
  "stops": {
    "count": Integer,
    "items": {
      "sequence": Integer,
      "stop_id": Integer,
      "name": String,
      "type": String,
      "category": String,
      "coordinate": {
        "lat": Float,
        "lng": Float
      },
      "is_available": Boolean
    }
  }
}
```

### 속성

| 필드명 | 설명 |
| --- | --- |
| `course_id` | 조회할 여행 코스의 ID입니다. |
| `name` | 해당 여행 코스의 이름입니다. |
| `duration_hours` | 해당 여행 코스의 총 소요시간입니다. |
| `stops` | 해당 코스를 구성하는 경유지들을 나타냅니다. |
| `stops.count` | 해당 코스를 구성하는 경유지의 총 개수입니다. |
| `stops.items` | 경유지들의 목록입니다. |
| `stops.items.sequence` | 해당 코스상 해당 경유지의 순번입니다. |
| `stops.items.stop_id` | 해당 경유지의 ID입니다. 장소인 경우 장소 ID, 행사인 경우 행사 ID를 나타냅니다. |
| `stops.items.name` | 해당 경유지의 이름입니다. |
| `stops.items.type` | 해당 경유지의 분류입니다. `place`, `event` 중 하나입니다. |
| `stops.items.category` | 해당 경유지의 세부 분류입니다. |
| `stops.items.coordinate` | 해당 경유지가 위치한 곳의 좌표 정보입니다. |
| `stops.items.coordinate.lat` | 해당 경유지가 위치한 곳의 위도입니다. |
| `stops.items.coordinate.lng` | 해당 경유지가 위치한 곳의 경도입니다. |
| `stops.items.is_available` | 해당 경유지가 현재 이용 가능한지의 여부를 나타냅니다. |


## 오류

다음 표는 이 메소드에 대한 호출에 대한 응답으로 API가 반환할 수 있는 오류들의 정보입니다.

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `401` | `INVALID_TOKEN` | 요청의 `Authorization` 헤더의 `Bearer` 토큰이 유효하지 않습니다. |
| `404` | `OUTING_COURSE_NOT_FOUND` | 요청에서 제공된 여행 코스 ID가 유효하나 여행 코스 ID가 가리키는 여행 코스를 찾을 수 없습니다. |
| `422` | `INVALID_OUTING_COURSE_ID` | 요청에서 제공된 여행 코스 ID가 유효하지 않습니다. |