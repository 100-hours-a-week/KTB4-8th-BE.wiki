# API 명세 - 여행 위시리스트에서 여행 코스 제거 API

## 요청

### HTTP 요청

```http
DELETE /api/v2/member/outing-wishlist/outing-courses/{outingCourseId}
```

### 매개변수

이 메소드는 요청 파라미터를 따로 필요로 하지 않습니다.

### 경로 변수

| 필드명 | 설명 |
| --- | --- |
| `outingCourseId` | 제거할 여행 코스의 ID입니다. |

### 본문

이 메소드는 요청 본문을 따로 필요로 하지 않습니다.

## 응답

요청에 성공할 경우 이 메소드는 다음과 같은 구조의 응답을 반환합니다.

```http
HTTP/1.1 204 No Content
Content-Type: application/json
Content-Length: 0
```

### 속성

이 메소드는 요청에 성공할 경우 별도의 응답 본문을 갖지 않습니다.

## 오류

다음 표는 이 메소드에 대한 호출에 대한 응답으로 API가 반환할 수 있는 오류들의 정보입니다.

| 유형 | 세부정보 | 설명 |
| --- | --- | --- |
| `오류 메시지(오류 코드)` | `대응되는 예외 이름` | 설명 |