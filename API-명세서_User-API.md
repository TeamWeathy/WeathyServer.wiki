# User API
| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id` | 유저 정보 조회 |

## Get User
- user id (기기번호 등 고유 식별자)로 유저의 정보를 조회

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id` | 유저 정보 조회 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 유저의 정보를 반환 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "user": {
        "id": 0,
        "nickname": "홍길동"
    },
    "code": 200,
    "message": "유저 정보 반환 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| user | object | 유저 정보 |
| - id | integer | 유저 id |
| - nickname | string | 유저 닉네임 |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |
