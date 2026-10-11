# 페이징

커서 기반 페이징

1. `cursor`를 담아 조회 요청 (기본 `size` 존재, ex: 50)

    - 기본 정렬 기준 필요 (ex: 생성 시간(`create_date`))

2. ```sql 
   select ... 
   from ... 
   where (create_date, id) < (:cursorCreateDate, :cursorId)
   order by create_date desc, id desc
   limit 51
   ```

    - 튜플 비교

    - 복합 인덱스

    - 응답에 `nextCursor` 정보를 줘야 하므로 `size + 1`만큼 조회

3. 결과 반환

    - 반환 결과가 `size`과 같거나 더 작다면 더 조회할 수 없었다는 뜻이므로, `hasNext`는 `false`가 됨

    - 애시당초 `size + 1`만큼 조회했으므로 반환할 결과에서 마지막 레코드는 빠져야 함

    - 결과를 DTO로 싸던 말던 하기
