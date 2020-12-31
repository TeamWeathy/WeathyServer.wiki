# Clothing API
| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/clothing` | 옷 정보 조회 |
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/clothing?category={category_id}` | 옷 추가 |
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/clothing` | 옷 삭제 |

## Get Clothing Array
- 옷 정보를 조회한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/clothing` | 옷 정보 조회 |

### Request

```json
Content-Type: application/json
```

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 옷 정보 리스트를 반환한다. |
| 400 Bad Request           | 요청이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "clothingArray": [
        {
            "id": 1,
            "categoryId": 2,
            "name": "까만 후드티"
        },
        {
            "id": 2,
            "categoryId": 3,
            "name": "기모 바지"
        }
    ]
}