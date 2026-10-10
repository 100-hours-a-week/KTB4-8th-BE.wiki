# API 명세 - 여행 위시리스트 조회 API

## 요청

### HTTP 요청

```http
GET /api/v2/member/outing-wishlist
```

### 매개변수

- 필수

| 필드명 | 설명 |
| --- | --- |
| `type` | 조회할 요소의 분류입니다. `place`(기본값), `event`, `outingCourse` 중 하나입니다. |

- 선택

| 필드명 | 설명 |
| --- | --- |
| `filterBy` | 조회 결과의 필터링 기준입니다. `location`, `ongoing` 중 하나입니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

### 속성

- `type`=`place`인 경우

| 필드명 | 설명 |
| --- | --- |
| `places` | 필터링 조건에 부합하는 장소들의 목록입니다. |
| `place_id` | 해당 장소의 ID입니다. |
| `name` | 해당 장소의 이름입니다. |
| `category` | 해당 장소의 세부 분류입니다. 예) 카페 |
| `description` | AI가 제공하는 해당 장소의 요약 정보입니다. | 
| `address_sg` | 시 + 구 형태로 제공되는 해당 장소의 주소입니다. |

- `type`=`place`인 경우

| 필드명 | 설명 |
| --- | --- |
| `places` | 필터링 조건에 부합하는 장소들의 목록입니다. |
| `place_id` | 해당 장소의 ID입니다. |
| `name` | 해당 장소의 이름입니다. |
| `category` | 해당 장소의 세부 분류입니다. 예) 카페 |
| `description` | AI가 제공하는 해당 장소의 요약 정보입니다. | 
| `address_sg` | 시 + 구 형태로 제공되는 해당 장소의 주소입니다. |

- `type`=`place`인 경우

| 필드명 | 설명 |
| --- | --- |
| `places` | 필터링 조건에 부합하는 장소들의 목록입니다. |
| `place_id` | 해당 장소의 ID입니다. |
| `name` | 해당 장소의 이름입니다. |
| `category` | 해당 장소의 세부 분류입니다. 예) 카페 |
| `description` | AI가 제공하는 해당 장소의 요약 정보입니다. | 
| `address_sg` | 시 + 구 형태로 제공되는 해당 장소의 주소입니다. |

### 예시

- `type`=`place`인 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "places": {
    {
      "place_id": 314,
      "name": "메가커피 성수점",
      "category": "카페",
      "description": "성수역 근처 건물 1층에 있는 메가커피",
      "address_sg": "서울시 성동구"
    },
    ...
  }
}
```

- `type`=`place`인 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "places": {
    {
      "place_id": 314,
      "name": "메가커피 성수점",
      "category": "카페",
      "description": "성수역 근처 건물 1층에 있는 메가커피",
      "address_sg": "서울시 성동구"
    },
    ...
  }
}
```

- `type`=`place`인 경우

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "places": {
    {
      "place_id": 314,
      "name": "메가커피 성수점",
      "category": "카페",
      "description": "성수역 근처 건물 1층에 있는 메가커피",
      "address_sg": "서울시 성동구"
    },
    ...
  }
}
```

## 오류

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `오류 메시지(오류 코드)` | `대응되는 예외 이름` | 설명 |