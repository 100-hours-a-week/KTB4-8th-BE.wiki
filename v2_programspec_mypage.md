# 프로그램 정의서 - 마이페이지

## 마이페이지

<img width="200" height="435" alt="마이페이지" src="https://github.com/user-attachments/assets/8ab982b3-21c0-40cc-a34d-692bb45cd825" />

### 필요한 API

- 회원 정보 조회 API(`GET /api/v2/member`)
  
- 회원의 연결된 서비스 조회 API(`GET /api/v2/member/external-connections`)

응답 본문으로 필요한 값:

회원의
- 연결된 서비스
- 마지막 작업을 실행한 일시

```
{
    "services_connected": {
        "name": String,
        "last_job_datetime": Date ("YYYY-MM-DD HH:mm:ss")
    }
}
```

### 의문점