# 프로그램 정의서 - 유튜브 연동 페이지

## 유튜브 연동 페이지

<img width="200" height="435" alt="유튜브 연동 페이지" src="https://github.com/user-attachments/assets/92c72c85-0451-45fa-9fd6-15eaafc31fee" />

### 필요한 API

- 유튜브 연동 정보 조회 API(`GET /api/v2/member/external-connections/youtube`)

응답 본문으로 필요한 값:

- 이메일
- 연결 상태
- 마지막 동기화 일시
- 불러온 좋아요 영상
- 분석 대기 중인 영상

```
{
    "email": String,
    "connection_status": String,
    "last_sync_datetime": Date ("YYYY-MM-DD HH:mm:ss"),
    "fetched_videos_count": Integer,
    "pending_videos_count": Integer
}
```

- 유튜브 연동 해제 API(`DELETE /api/v2/member/youtube-connection`)
  

### 의문점