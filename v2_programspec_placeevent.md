# 프로그램 정의서 - 보관한 장소/이벤트 상세 페이지

## 보관한 장소 상세 페이지

<img width="200" height="435" alt="보관한 장소 상세 페이지" src="https://github.com/user-attachments/assets/cee26699-cc0d-42f1-b0d4-de3de5e94850" />
<img width="200" height="435" alt="보관한 장소 상세 페이지 - 삭제 팝업" src="https://github.com/user-attachments/assets/c4caaa04-ab0d-4342-a19f-3da87cbc9163" />

### 필요한 API

- 보관한 장소 상세 조회(`GET /api/v2/member/saved-journey/places/{placeId}`)

응답 본문으로 필요한 값:

보관한 장소의
- 이름
- 카테고리
- 주소 (시 + 구)
- 상세 주소 (도로명주소)
- 좌표 (위도, 경도)
- AI 장소 요약
- 해당 장소가 발견된 콘텐츠들의 링크
- 저장일

응답 본문 설명

```
{
    "place_id": Integer,
    "name": String,
    "category": String,
    "address_sg": String (시 + 구),
    "address_road": String,
    "coordinate": {
        "lat": Float,
        "lng": Float
    },
    "description": String,
    "videos_featured_link": {
        "https://youtube.com/watch/...",
        ...
    },
    "save_date": Date ("YYYY-MM-DD")
}
```

- 보관한 장소 보관함에서 제거(`DELETE /api/v2/member/saved-journey/places/{placeId}`)

### 의문점

## 보관한 이벤트 상세 페이지

<img width="200" height="435" alt="보관한 이벤트 상세 페이지" src="https://github.com/user-attachments/assets/42371629-4386-486a-af84-1f6e6f4456d9" />

### 필요한 API

- 보관한 이벤트 상세 조회 API(`GET /api/v2/member/saved-journey/events/{eventId}`)

응답 본문으로 필요한 값:

보관한 이벤트의
- 이름
- 시작일
- 종료일
- 카테고리 (팝업스토어 등)
- 개최 장소명
- 개최 장소 주소 (시 + 구)
- 개최 장소 상세 주소 (도로명주소)
- 개최 장소 좌표 (위도, 경도)
- AI 요약
- 연결된 콘텐츠 목록

```
{
    "event_id": Integer,
    "name": Integer,
    "category": String,
    "description": String,
    "videos_featured_link": {
        "https://youtube.com/watch/...",
        ...
    },
    "start_date": Date ("YYYY-MM-DD"),
    "end_date": Date ("YYYY-MM-DD"),
    "place": {
      "name": String,
      "address_sg": String (시 + 구),
      "address_road": String,
      "coordinate": {
        "lat": Float,
        "lng": Float
      },
    }
}
```

- 보관한 이벤트 보관함에서 제거 API(`DELETE /api/v2/member/saved-journey/events/{eventId}`)

### 의문점