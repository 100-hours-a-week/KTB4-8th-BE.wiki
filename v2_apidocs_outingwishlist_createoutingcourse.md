# API 명세 - 여행 위시리스트에 여행 코스 추가 API

## 요청

### HTTP 요청

```
POST /api/v2/member/outing-wishlist/outing-courses
```

### 본문

| 필드명 | 설명 |
| --- | --- |
| `outing_course_id` | 추가할 코스의 ID |

- 예시

```json
{
  "outing_course_id": 15406
}
```

## 응답

이 API는 성공적인 응답 시 본문이 없으며, `Location` 헤더에 저장된 여행 코스의 URI를 담아 전달합니다.

### 예시

```http
HTTP/1.1 201 Created
Location: /api/v2/member/outing-wishlist/outing-courses/235
Content-Length: 0
```

## 오류

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `오류 메시지(오류 코드)` | `대응되는 예외 이름` | 설명 |