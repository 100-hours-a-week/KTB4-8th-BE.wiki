# 여행 위시리스트 도메인

## 데이터베이스 스키마

- 주요 테이블
  - `member`: 회원 정보 (회원 ID)
  - `outing_wishlist_entry`: 여행 위시리스트 요소 (순번 등)
  - `outing_course`: 여행 코스 (여행 코스 ID)
  - `outing_guide`: 장소/이벤트 정보 (단일 테이블 상속)

## API 명세

### 목차

- [여행 위시리스트에 여행 코스 추가 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%97%AC%ED%96%89-%EC%BD%94%EC%8A%A4-%EB%B3%B4%EA%B4%80-api)
- [여행 위시리스트에 추가한 장소 목록 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%EC%9E%A5%EC%86%8C-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에 추가한 행사 목록 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%ED%96%89%EC%82%AC-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에 추가한 여행 코스 목록 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%EC%97%AC%ED%96%89-%EC%BD%94%EC%8A%A4-%EB%AA%A9%EB%A1%9D-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에 추가한 장소 상세 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%EC%9E%A5%EC%86%8C-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에 추가한 행사 상세 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%ED%96%89%EC%82%AC-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에 추가한 여행 코스 상세 조회 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90-%EC%B6%94%EA%B0%80%ED%95%9C-%EC%97%AC%ED%96%89-%EC%BD%94%EC%8A%A4-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C-api)
- [여행 위시리스트에서 장소 제거 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-%EC%9E%A5%EC%86%8C-%EC%A0%9C%EA%B1%B0-api)
- [여행 위시리스트에서 행사 제거 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A0%9C%EA%B1%B0-api)
- [여행 위시리스트에서 여행 코스 제거 API](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EC%97%AC%ED%96%89-%EC%9C%84%EC%8B%9C%EB%A6%AC%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-%EC%97%AC%ED%96%89-%EC%BD%94%EC%8A%A4-%EC%A0%9C%EA%B1%B0-api)

### 여행 위시리스트에 여행 코스 보관 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_createoutingcourse): `POST /api/v2/member/outing-wishlist/outing-courses`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세

  - 요청

    - 본문 (`@Valid @RequestBody`)

      - `outing_course_id`: `Long`(`@NotNull` `@Positive`)

  - 처리 로직
    1. 요청 본문 유효성 검증, 실패 시 422 오류 반환
        - `"INVALID_OUTING_COURSE_ID"`, `"유효하지 않은 코스 ID입니다."`

    2. 액세스 토큰에서 회원 id 추출
        - `Long.valueOf(jwt.getSubject)`

    3. 서비스 계층에 요청
        - `member_id`
        - `...Request`

    4. `outing_course_id`를 통해 Repository에 해당 여행 코스의 존재 여부 확인

        - 여행 코스가 존재하는 지 확인, 존재하지 않을 시 404 오류 반환 

           - `"OUTING_COURSE_NOT_FOUND"`, `"여행 코스를 찾을 수 없습니다."`
           - ```java
             .findById(outingCourseId).orElseThrow(() -> new OutingCourseNotFoundException())
             ```
           - 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

    5. 여행 위시리스트 엔티티 생성 `(member_id, type="place", outing_course_id, save_datetime)`
        - `(memberId, outingCourseId, Instant.now())`

    6. Repository에 저장

         - 만약 저장 중 해당 코스가 기존에 저장된 코스와 중복인 경우 409 오류 반환

           - `"OUTING_COURSE_DUPLICATE"`, `"기존에 저장된 코스와 중복됩니다."`
           - ```java
             ...Repository.findByMemberIdAndOutingCourseId(memberId, outingCourseId)
                 .ifPresent(() -> new OutingCourseDuplicateException());
             ...Repository.save(...);
             ```

  - 트랜잭션 관리
    - 엔티티 생성 및 Repository 저장은 원자적으로 처리되어야 함
    - `(member_id, outing_course_id)`에 UNIQUE 제약 조건이 필요할 듯?

### 여행 위시리스트에 추가한 장소 목록 조회 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_read): `GET /api/v2/member/outing-wishlist`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세

  - 요청

    - 파라미터 (`@RequestParam`)

      - `type`: `OutingWishlistEntryType` `(defaultValue = "place")`
        - ```java
          public enum OutingWishlistEntryType { 
            PLACE("place"), 
            EVENT("event"), 
            OUTING_COURSE("outingCourse")

            ...
          }
          ```
      - `filterBy`: `OutingWishlistEntryFilterBy`(`location`(`type` = `place` 또는 `outingCourse`인 경우에만 유효), `ongoing`(`type` = `event`인 경우에만 유효) 중 하나, `@NotBlank`, `required = false`)
        - ```java
          public enum OutingWishlistEntryFilterBy {
            LOCATION("location"),
            ONGOING("ongoing")

            ...
          }
          ```

  - 처리 로직
    1. 요청 파라미터가 유효성 검증, 실패 시 422 오류 반환
        - `"INVALID_TYPE"`, `"유효하지 않은 분류입니다."`
        - `"INVALID_FILTER"`, `"유효하지 않은 필터 조건입니다."`

    2. 액세스 토큰에서 회원 id 추출
        - ```java
          Long.valueOf(jwt.getSubject)
          ```

    3. 서비스 계층에 요청
        - `memberId`
        - `type`
        - `filterBy`

    4. 회원의 위시리스트 요소 테이블과 (`WHERE member_id = ???`):
        - 장소 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `place`인 경우)
        - 행사 테이블을 조인하고, `현재 시간 < event.end_datetime`로 필터링 진행한 결과 반환 (`type` = `event`인 경우)
        - 여행 코스 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `outingCourse`인 경우)
        - 장소, 행사, 여행 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요
        - QueryDSL 필요?

    5. 검색 결과가 0건일 시, 빈 리스트 반환

### 여행 위시리스트에 추가한 행사 목록 조회 API
[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_read): `GET /api/v2/member/outing-wishlist/events`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세

  - 요청

    - 파라미터 (`@RequestParam`)

      - `type`: `OutingWishlistEntryType` `(defaultValue = "place")`
        - ```java
          public enum OutingWishlistEntryType { 
            PLACE("place"), 
            EVENT("event"), 
            OUTING_COURSE("outingCourse")

            ...
          }
          ```
      - `filterBy`: `OutingWishlistEntryFilterBy`(`location`(`type` = `place` 또는 `outingCourse`인 경우에만 유효), `ongoing`(`type` = `event`인 경우에만 유효) 중 하나, `@NotBlank`, `required = false`)
        - ```java
          public enum OutingWishlistEntryFilterBy {
            LOCATION("location"),
            ONGOING("ongoing")

            ...
          }
          ```

  - 처리 로직
    1. 요청 파라미터가 유효성 검증, 실패 시 422 오류 반환
        - `"INVALID_TYPE"`, `"유효하지 않은 분류입니다."`
        - `"INVALID_FILTER"`, `"유효하지 않은 필터 조건입니다."`

    2. 액세스 토큰에서 회원 id 추출
        - ```java
          Long.valueOf(jwt.getSubject)
          ```

    3. 서비스 계층에 요청
        - `memberId`
        - `type`
        - `filterBy`

    4. 회원의 위시리스트 요소 테이블과 (`WHERE member_id = ???`):
        - 장소 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `place`인 경우)
        - 행사 테이블을 조인하고, `현재 시간 < event.end_datetime`로 필터링 진행한 결과 반환 (`type` = `event`인 경우)
        - 여행 코스 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `outingCourse`인 경우)
        - 장소, 행사, 여행 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요
        - QueryDSL 필요?

    5. 검색 결과가 0건일 시, 빈 리스트 반환

### 여행 위시리스트에 추가한 여행 코스 목록 조회 API
[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_read): `GET /api/v2/member/outing-wishlist/outing-courses`

- 권한
  - 로그인한 사용자 (유효하며 블랙리스트에 등재되지 않은 액세스 토큰 보유)

- 구현 상세

  - 요청

    - 파라미터 (`@RequestParam`)

      - `type`: `OutingWishlistEntryType` `(defaultValue = "place")`
        - ```java
          public enum OutingWishlistEntryType { 
            PLACE("place"), 
            EVENT("event"), 
            OUTING_COURSE("outingCourse")

            ...
          }
          ```
      - `filterBy`: `OutingWishlistEntryFilterBy`(`location`(`type` = `place` 또는 `outingCourse`인 경우에만 유효), `ongoing`(`type` = `event`인 경우에만 유효) 중 하나, `@NotBlank`, `required = false`)
        - ```java
          public enum OutingWishlistEntryFilterBy {
            LOCATION("location"),
            ONGOING("ongoing")

            ...
          }
          ```

  - 처리 로직
    1. 요청 파라미터가 유효성 검증, 실패 시 422 오류 반환
        - `"INVALID_TYPE"`, `"유효하지 않은 분류입니다."`
        - `"INVALID_FILTER"`, `"유효하지 않은 필터 조건입니다."`

    2. 액세스 토큰에서 회원 id 추출
        - ```java
          Long.valueOf(jwt.getSubject)
          ```

    3. 서비스 계층에 요청
        - `memberId`
        - `type`
        - `filterBy`

    4. 회원의 위시리스트 요소 테이블과 (`WHERE member_id = ???`):
        - 장소 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `place`인 경우)
        - 행사 테이블을 조인하고, `현재 시간 < event.end_datetime`로 필터링 진행한 결과 반환 (`type` = `event`인 경우)
        - 여행 코스 테이블을 조인하고, `location`에 따라 한 번 더 필터링 진행한 결과 반환 (`type` = `outingCourse`인 경우)
        - 장소, 행사, 여행 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요
        - QueryDSL 필요?

    5. 검색 결과가 0건일 시, 빈 리스트 반환

### 여행 위시리스트에 추가한 장소 상세 조회 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_readplace): `GET /api/v2/member/outing-wishlist/places/{placeId}`

- 요청

  - 경로 변수 (`@PathVariable`)

    - `placeId`: `Long` (`@Positive`)

- 권한
  - 로그인한 사용자

- 구현 상세
  - 처리 로직
     1. `placeId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_PLACE_ID"`, `"유효하지 않은 장소 ID입니다."`

     2. 서비스 계층에 요청
         - `memberId`
         - `placeId`

     3. `placeId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"PLACE_NOT_FOUND"`, `"장소를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(placeId).orElseThrow(() -> new PlaceNotFoundException())
           ```
         - 장소는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

     4. Repository에서 `placeId`가 가리키는 장소 조회 후 반환

### 여행 위시리스트에 추가한 행사 상세 조회 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_readevent): `GET /api/v2/member/outing-wishlist/events/{eventId}`

- 요청

  - 경로 변수 (`@PathVariable`)

    - `eventId`: `Long` (`@Positive`)

- 권한
  - 로그인한 사용자

- 구현 상세
  - 처리 로직
     1. `eventId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_EVENT_ID"`, `"유효하지 않은 행사 ID입니다."`

     2. 서비스 계층에 요청
         - `memberId`
         - `eventId`

     3. `eventId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"EVENT_NOT_FOUND"`, `"행사를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(eventId).orElseThrow(() -> new EventNotFoundException())
           ```
         - 행사는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

     4. Repository에서 `eventId`가 가리키는 행사 조회 후 반환

### 여행 위시리스트에 추가한 여행 코스 상세 조회 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_readoutingcourse): `GET /api/v2/member/outing-wishlist/outing-courses/{outingCourseId}`

- 권한
  - 로그인한 사용자

- 요청

  - 경로 변수 (`@PathVariable`)

    - `outingCourseId`: `Long` (`@Positive`)

- 구현 상세
  - 처리 로직

     1. `outingCourseId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_OUTING_COURSE_ID"`, `"유효하지 않은 여행 코스 ID입니다."`

     2. 서비스 계층에 요청
         - `memberId`
         - `outingCourseId`

     3. `outingCourseId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"OUTING_COURSE_NOT_FOUND"`, `"여행 코스를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(outingCourseId).orElseThrow(() -> new OutingCourseNotFoundException)
           ```
         - 여행 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

     4. Repository에서 `outingCourseId`가 가리키는 여행 코스 조회 후 반환

### 여행 위시리스트에서 장소 제거 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_deleteplace): `DELETE /api/v2/member/outing-wishlist/places/{placeId}`

- 요청

  - 경로 변수 (`@PathVariable`)

    - `placeId`: `Long` (`@Positive`)

- 권한
  - 로그인한 사용자

- 구현 상세
  - 처리 로직
      1. `placeId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_PLACE_ID"`, `"유효하지 않은 장소 ID입니다."`

      2. 서비스 계층에 요청
         - `memberId`
         - `placeId`

      3. `placeId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"PLACE_NOT_FOUND"`, `"장소를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(placeId).orElseThrow(() -> new PlaceNotFoundException())
           ```
         - 장소는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

      4. Repository에서 `placeId`가 가리키는 장소 삭제
         - `.delete()`

- 트랜잭션 관리
  - Soft Delete 정책 (`@Transactional` 필요)

### 여행 위시리스트에서 행사 제거 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_deleteevent): `DELETE /api/v2/member/outing-wishlist/events/{eventId}`

- 요청

  - 경로 변수 (`@PathVariable`)

    - `eventId`: `Long` (`@Positive`)

- 권한
  - 로그인한 사용자

- 구현 상세
  - 처리 로직
     1. `eventId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_EVENT_ID"`, `"유효하지 않은 행사 ID입니다."`

     2. 서비스 계층에 요청
         - `memberId`
         - `eventId`

     3. `eventId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"EVENT_NOT_FOUND"`, `"행사를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(eventId).orElseThrow(() -> new EventNotFoundException())
           ```
         - 행사는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

     4. Repository에서 `eventId`가 가리키는 행사 삭제
         - `.delete()`

- 트랜잭션 관리
  - Soft Delete 정책 (`@Transactional` 필요)

### 여행 위시리스트에서 여행 코스 제거 API

[목차로 돌아가기](https://github.com/100-hours-a-week/KTB4-8th-BE/wiki/v2_techspec_journeywishlist#%EB%AA%A9%EC%B0%A8)

- [API 명세](v2_apidocs_outingwishlist_deleteoutingcourse): `DELETE /api/v2/member/outing-wishlist/outing-courses/{outingCourseId}`

- 요청

  - 경로 변수 (`@PathVariable`)

    - `outingCourseId`: `Long` (`@Positive`)

- 권한
  - 로그인한 사용자

- 구현 상세
  - 처리 로직

     1. `outingCourseId`의 유효성 검증, 실패 시 422 오류 반환
         - `"INVALID_OUTING_COURSE_ID"`, `"유효하지 않은 여행 코스 ID입니다."`

     2. 서비스 계층에 요청
         - `memberId`
         - `outingCourseId`

     3. `outingCourseId`의 존재 여부 확인, 존재하지 않을 시 404 오류 반환
         - `"OUTING_COURSE_NOT_FOUND"`, `"여행 코스를 찾을 수 없습니다."`
         - ```java
           ...Repository.findById(outingCourseId).orElseThrow(() -> new OutingCourseNotFoundException())
           ```
         - 여행 코스는 Soft Delete 정책이 적용되어 `WHERE delete_datetime = null`의 추가 조건 필요

     4. Repository에서 `outingCourseId`가 가리키는 여행 코스 삭제
         - `.delete()`

- 트랜잭션 관리
  - Soft Delete 정책 (`@Transactional` 필요)