# API 명세 - 여행 위시리스트에 추가한 장소 상세 조회 API

## 요청

### HTTP 요청

```http
GET /api/v2/member/outing-wishlist/places/{placeId}
```

### 매개변수

이 메소드는 요청 매개변수를 따로 필요로 하지 않습니다.

### 경로 변수

| 필드명 | 설명 |
| --- | --- |
| `placeId` | 조회할 장소의 ID입니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

### 속성

| 필드명 | 설명 |
| --- | --- |
| `place_id` | 해당 장소의 ID입니다. |
| `name` | 해당 장소의 이름입니다. |
| `category` | 해당 장소의 세부 분류입니다. 예) 카페 |
| `address_sg` | 시 + 구 형태로 제공되는 해당 장소의 주소입니다. | 
| `address_road` | 도로명 주소 형태로 제공되는 해당 장소의 주소입니다. |
| `coordinate` | 해당 장소가 위치한 곳의 좌표 정보입니다. |
| `coordinate.lat` | 해당 장소가 위치한 곳의 위도입니다. |
| `coordinate.lng` | 해당 장소가 위치한 곳의 경도입니다. |
| `description` | AI가 제공하는 해당 장소의 요약 정보입니다. |
| `videos_featured_link` | 해당 장소가 추출되었던 유튜브 영상들의 목록입니다. |
| `save_date` | `yyyy-MM-dd`의 형태로 제공되는 해당 장소가 여행 위시리스트에 추가되었던 날짜입니다. |

### 예시

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "place_id": 12415,
    "name": "메가커피 성수점",
    "category": "카페",
    "address_sg": "서울시 성동구",
    "address_road": "서울특별시 성동구 아차산로 100",
    "coordinate": {
        "lat": 37.5441,
        "lng": 127.0560
    },
    "description": "성수역 근처 건물 1층에 있는 메가커피",
    "videos_featured_link": {
        "https://www.youtube.com/watch?v=8tmaJYDMp5w",
        ...
    },
    "save_date": "2026-10-10"
}
```

## 오류

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `401` | `INVALID_TOKEN` | 요청의 `Authorization` 헤더의 `Bearer` 토큰이 유효하지 않습니다. |
| `404` | `PLACE_NOT_FOUND` | 요청에서 제공된 장소 ID가 유효하나 장소 ID가 가리키는 장소를 찾을 수 없습니다.
| `422` | `INVALID_PLACE_ID` | 요청에서 제공된 장소 ID가 유효하지 않습니다. |