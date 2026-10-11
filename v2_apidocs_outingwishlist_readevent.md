# API 명세 - 여행 위시리스트에 추가한 행사 상세 조회 API

## 요청

### HTTP 요청

```http
GET /api/v2/member/outing-wishlist/events/{eventId}
```

### 매개변수

이 메소드는 요청 파라미터를 따로 필요로 하지 않습니다.

### 경로 변수

| 필드명 | 설명 |
| --- | --- |
| `eventId` | 조회할 이벤트의 ID입니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

요청에 성공할 경우 이 메소드는 다음과 같은 구조의 응답을 반환합니다.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "event_id": Integer,
    "name": Integer,
    "category": String,
    "description": String,
    "videos_featured_link": {
        "https://youtube.com/watch/...",
        ...
    },
    "start_date": Date,
    "end_date": Date,
    "place": {
      "name": String,
      "address_sg": String,
      "address_road": String,
      "coordinate": {
        "lat": Float,
        "lng": Float
      },
    }
}
```

### 속성

| 필드명 | 설명 |
| --- | --- |
| `event_id` | 해당 행사의 ID입니다. |
| `name` | 해당 행사의 이름입니다. |
| `category` | 해당 행사의 세부 분류입니다. 예) 팝업스토어 |
| `description` | AI가 제공하는 해당 행사의 요약 정보입니다. |
| `videos_featured_link` | 해당 행사가 추출되었던 유튜브 영상들의 주소 목록입니다. |
| `start_date` | 'yyyy-MM-dd'의 형식으로 제공되는 해당 행사가 시작하는 날짜입니다. `null`은 해당 행사가 아직 운영 기간이 정해지지 않았음을 나타냅니다. |
| `end_date` | 'yyyy-MM-dd'의 형식으로 제공되는 해당 행사가 종료하는 날짜입니다. `null`은 해당 행사가 아직 운영 기간이 정해지지 않았음을 나타냅니다. |
| `place` | 해당 행사가 진행되는 장소를 나타내는 필드입니다. |
| `place.name` | 해당 장소의 이름입니다. |
| `place.address_sg` | 시 + 구 형태로 제공되는 해당 장소의 주소입니다. | 
| `place.address_road` | 도로명 주소 형태로 제공되는 해당 장소의 주소입니다. |
| `place.coordinate` | 해당 장소가 위치한 곳의 좌표 정보입니다. |
| `place.coordinate.lat` | 해당 장소가 위치한 곳의 위도입니다. |
| `place.coordinate.lng` | 해당 장소가 위치한 곳의 경도입니다. |


## 오류

다음 표는 이 메소드에 대한 호출에 대한 응답으로 API가 반환할 수 있는 오류들의 정보입니다.

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `401` | `INVALID_TOKEN` | 요청의 `Authorization` 헤더의 `Bearer` 토큰이 유효하지 않습니다. |
| `404` | `EVENT_NOT_FOUND` | 요청에서 제공된 행사 ID가 유효하나 행사 ID가 가리키는 행사를 찾을 수 없습니다. |
| `422` | `INVALID_EVENT_ID` | 요청에서 제공된 행사 ID가 유효하지 않습니다. |