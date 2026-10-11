# API 명세 - 여행 위시리스트에 여행 코스 추가 API

## 요청

### HTTP 요청

```
POST /api/v2/member/outing-wishlist/outing-courses
```

### 매개변수

이 메소드는 요청 파라미터를 따로 필요로 하지 않습니다.

### 본문

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| `outing_course_id` | `Integer` | 추가할 코스의 ID |

- 예시

```json
{
  "outing_course_id": 15406
}
```

## 응답

요청에 성공할 경우 이 메소드는 다음과 같은 구조의 응답을 반환합니다.

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v2/member/outing-wishlist/outing-courses/235
Content-Length: 0
```

`Location` 헤더는 저장된 여행 코스의 URI를 가리킵니다.

### 속성

이 메소드는 요청에 성공할 경우 별도의 응답 본문을 갖지 않습니다.

## 오류

다음 표는 이 메소드에 대한 호출에 대한 응답으로 API가 반환할 수 있는 오류들의 정보입니다.

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `401` | `INVALID_TOKEN` | 요청의 `Authorization` 헤더의 `Bearer` 토큰이 유효하지 않습니다. |
| `404` | `OUTING_COURSE_NOT_FOUND` | 추가하려는 여행 코스의 ID는 유효하나 해당 ID로 여행 코스를 찾을 수 없습니다. |
| `409` | `OUTING_COURSE_DUPLICATE` | 추가하려는 여행 코스가 기존의 여행 위시리스트 항목과 중복됩니다. |
| `422` | `INVALID_OUTING_COURSE_ID` | 추가하려는 여행 코스의 ID가 유효하지 않습니다. |