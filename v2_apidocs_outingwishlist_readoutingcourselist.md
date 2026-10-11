# API 명세 - 여행 위시리스트에 추가한 여행 코스 목록 조회 API

## 요청

### HTTP 요청

```http
GET /api/v2/member/outing-wishlist/outing-courses
```

### 매개변수

- 필수

이 메소드는 요청 시 필수로 요구하는 파라미터가 없습니다.

- 선택

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| `location` | `String` | 조회할 코스의 지역 기반 필터의 기준이 될 지역입니다. 유효한 지역은 도, 광역/특별시의 영문 명칭입니다. (예: `"incheon"`) |
| `cursor` | `String` | 조회할 페이지의 커서입니다. 누락될 경우 결과의 첫 번째 페이지를 조회합니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

요청에 성공할 경우 이 메소드는 다음과 같은 구조의 응답을 반환합니다.

```http
HTTP/1.1 200 OK
Content-Type: application/json
{
  "next_cursor": String,
  "courses": {
    {
      "course_id": Integer,
      "name": String,
      "address_sg": String,
      "duration_hours": Integer,
      "save_date": Date,
      "stops": {
        "count": Integer,
        "items": {
          {
            "sequence": Integer,
            "stop_id": Integer,
            "name": String,
            "type": String,
            "category": String,
            "start_date": Date,
            "end_date": Date
          },
          ...
        }
      } 
    },
    ...
  }
}
```

### 속성

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| `next_cursor` | `String` | 다음 페이지의 커서입니다. `null`일 경우 더 이상 조회할 결과가 없음을 의미합니다. |
| `courses` | `List` | 필터링 조건에 부합하는 여행 코스들의 목록입니다. |
| `course_id` | `Integer` | 해당 여행 코스의 ID입니다. |
| `name` | `String` | 해당 여행 코스의 이름입니다. |
| `address.sg` | `String` | 시 + 구 형태로 제공되는 해당 여행 코스가 진행될 지역입니다. |
| `duration_hours` | `Integer` | 해당 여행 코스의 총 소요 시간입니다. |
| `save_date` | `Date` (`"yyyy-MM-dd"`) | 해당 여행 코스가 여행 위시리스트에 추가된 날짜입니다. |
| `stops` | | 해당 여행 코스를 구성하는 요소들을 나타냅니다. |
| `stops.count` | `Integer` | 해당 여행 코스들을 구성하는 요소의 총 개수입니다. |
| `stops.items` | `List` | 해당 여행 코스들을 구성하는 요소들의 목록입니다. |
| `stops.items.sequence` | `Integer` | 해당 여행 코스를 구성하는 요소의 순번입니다. |
| `stops.items.stop_id` | `Integer` | 해당 여행 코스를 구성하는 요소의 ID입니다. |
| `stops.items.name` | `String` | 해당 여행 코스를 구성하는 요소의 이름입니다. |
| `stops.items.type` | `String` | 해당 여행 코스를 구성하는 요소의 대분류입니다. (예: 장소) |
| `stops.items.category` | `String` | 해당 여행 코스를 구성하는 요소의 소분류입니다. (예: 카페) |
| `stops.items.start_date` | `Date`(`"yyyy-MM-dd"`) | 해당 여행 코스를 구성하는 행사의 시작일입니다. `stops.items.type` = `event`가 아닐 경우 `null`입니다. |
| `stops.items.end_date` | `Date`(`"yyyy-MM-dd"`) | 해당 여행 코스를 구성하는 행사의 종료일입니다. `stops.items.type` = `event`가 아닐 경우 `null`입니다. |

## 오류

다음 표는 이 메소드에 대한 호출에 대한 응답으로 API가 반환할 수 있는 오류들의 정보입니다.

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `401` | `INVALID_TOKEN` | 요청의 `Authorization` 헤더의 `Bearer` 토큰이 유효하지 않습니다. |
| `404` | `PAGE_NOT_FOUND` | 요청에서 제공한 커서는 유효하나 커서가 가리키는 조회 결과 페이지를 찾을 수 없습니다. |
| `422` | `INVALID_FILTER` | 요청에서 제공한 필터 조건이 유효하지 않습니다. |
| `422` | `INVALID_CURSOR` | 요청에서 제공한 커서가 유효하지 않습니다. |