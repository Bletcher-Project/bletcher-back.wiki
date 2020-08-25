## Auth Router

### Post Auth (로그인) /api/auth/

#### Body

- id
- password

### Get Auth (토큰 인증) /api/auth

#### Headers

- x-access-token

### Get Auth Check (토큰 정보 체크) /api/auth/check

#### Headers

- x-access-token