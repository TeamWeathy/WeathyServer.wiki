# User API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:| :---: |
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users` | 유저 생성 | <ul><li>[ ] </li></ul>|
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id` | 유저 정보 수정 | <ul><li>[ ] </li></ul>|


## Create User
- user 생성 api

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users` | 유저 생성|

### Header
```json
Content-Type: application/json
```

### Request Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `uuid` | string | 기기 고유 식별자 | Y |
| `nickname` | string | 유저 닉네임 | Y |

### 성공 시 Response Body
```json
{
    "user": {
        "id": 0,
        "nickname": "홍길동",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
     },
    "message": "유저 생성 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| user | object | 유저 |
| - id | integer | 유저 id  |
| - nickname | string | 유저 닉네임  |
| - token | string | 토큰 |
| message | string | 상태 메시지 |

## Modify User
- user 수정 api

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id` | 유저 정보 수정 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 수정할 유저 id | Y |

### Request Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `nickname` | integer | 유저 고유 식별자 | Y |


### 성공 시 Response Body
```json
{
    "user": {
         "id": 0,
         "nickname": "홍길동",
         "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
     },

    "message": "유저 생성 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| user | object | 유저 |
| - id | integer | 유저 id  |
| - nickname | string | 유저 닉네임  |
| - token | string | 토큰 |
| message | string | 상태 메시지 |