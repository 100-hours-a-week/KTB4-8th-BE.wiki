# 프로그램 정의서 - 보관함 상세 페이지

## 장소 탭

<img width="200" height="435" alt="보관함 상세 페이지 - 장소 탭" src="https://github.com/user-attachments/assets/e30ce073-855a-44a9-80cc-07aa0e4b7829" />

<img width="200" height="435" alt="보관함 상세 페이지 - 장소 탭 - 지역 필터" src="https://github.com/user-attachments/assets/0fcea3f5-eebd-4bad-9311-4195193acb55" />

### 필요한 API 

- 보관한 장소 목록 조회 API(`GET /api/v2/outing-collection-private?type=place&filterBy=location`)

  - type: 장소, 이벤트, 코스 (String)
  - filterBy: 필터링 기준 (String)
    - 지역 기반 필터링만 제공하므로 "location"만 유효

응답 본문으로 필요한 값: 

각 장소의

- 보관함 ID (링크 제공용)
- 이름
- 카테고리 (카페 등)
- 지역 (시+구)
- 설명

```
{
  "places": {
    {
      "place_id": Integer,
      "name": String,
      "category": String,
      "location": String,
      "description": String
    },
    ...
  }
}
```

### 의문점

- '전체 유형'의 정렬 기준은 화면 정의서에 의하면 더미 값임. 더미 값이 맞는지?
- 장소 정렬의 기준이 될 장소는 화면 정의서에 나온 예시처럼 서울, 경기, ... 인지, 아니면 화면 정의서에 기술된 대로 모든 시, 도를 포함하는 지?

## 이벤트 탭

<img width="200" height="435" alt="보관함 상세 페이지 - 이벤트 탭" src="https://github.com/user-attachments/assets/ef96defb-231a-477d-b30f-5c94350e8bce" />
<img width="200" height="435" alt="보관함 상세 페이지 - 지난 이벤트 탭" src="https://github.com/user-attachments/assets/b6ddb072-ffed-4e21-a32b-e1034c023049" />

지난 이벤트 탭은 이벤트 탭에 합병될 예정

### 필요한 API

- 보관한 이벤트 조회 API(`GET /api/v2/outing-collection-private?type=event&enableInvalid=true`)

  - type: 장소, 이벤트, 코스 (String)
  - enableInvalid: 지난 이벤트를 표시할 지 여부 (Boolean)

응답 본문으로 필요한 값: 

각 이벤트의

- 보관함 ID (링크 제공용)
- 이름
- 카테고리 (카페 등)
- 지역 (시+구)
- 설명

```
{
  "places": {
    {
      "place_id": Integer,
      "name": String,
      "category": String,
      "location": String,
      "description": String
    },
    ...
  }
}
```

### 의문점


## 코스 탭

<img width="200" height="435" alt="보관함 상세 페이지 - 코스 탭" src="https://github.com/user-attachments/assets/ddcd31b5-e4a1-45e5-96e0-d3ca28115f8d" />
<img width="200" height="435" alt="보관함 상세 페이지 - 코스 탭 - 지역 필터" src="https://github.com/user-attachments/assets/3d9bc5b4-55b9-401f-8575-a04f8f92b7c5" />

### 필요한 API

- 보관한 코스 조회 API

### 의문점

## 예외 처리

<img width="200" height="435" alt="보관함 상세 페이지 - 조건에 해당하는 결과 없음" src="https://github.com/user-attachments/assets/72d790ff-5934-4010-848a-ce19a0e854b5" />
<img width="200" height="435" alt="보관함 상세 페이지 - 조회 실패" src="https://github.com/user-attachments/assets/99b5ac64-c726-4721-82ef-f87f809ae5c5" />
<img width="200" height="435" alt="보관함 상세 페이지 - 조회 재시도" src="https://github.com/user-attachments/assets/74143f1d-e87c-4525-be15-52cfb395aa91" />

### 필요한 API

### 의문점
