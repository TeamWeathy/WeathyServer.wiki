# Authorization API
| 메소드 | 경로 | 설명 | 구현 여부 |
| :---: | --- | :---: | :---: |
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/auth/login` | 로그인 |<ul><li>[ ] </li></ul>|

## Login
- 앱을 실행할 때 로그인을 진행한다 (uuid 이용하여)

| 메소드 | 경로 | 설명 | 구현 여부 |
| :---: | --- | :---: | :---: |
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/auth/login` | 로그인 |<ul><li>[ ] </li></ul>|

### Header

```json
Content-Type: application/json
```

### Body
| Name | Type | Description | Mandatory |
| --- | --- | --- | --- |
| `uuid` | string | 기기 고유 식별자 | Y |

- 예시

```json
{
    "uuid": "xxxxxx"
}

### uuid에 해당하는 유저가 있을 시 Response Body
```json
{
    "user": {
        "id": 0,
        "nickname": "홍길동",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
    },
    "message": "로그인 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| user? | object | 유저 정보 |
| - id | integer | 유저 id |
| - nickname | string | 유저 닉네임 |
| - token | string | 토큰 |
| message | string | 상태 메시지 |

### uuid에 해당하는 유저 정보가 없을 시 Response Body
- status code 401으로 줄 것임.

```json
{
    "user": null,
    "message": "유저 정보 없음"
}
