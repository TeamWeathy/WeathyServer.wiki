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

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 옷 정보 리스트를 반환한다. |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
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
    ],
    "code": 200,
    "message": "옷 정보 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| clothingArray | array | 옷 정보들의 array |
| - id | integer | 옷 id |
| - categoryId | integer | 옷의 카테고리 id |
| - name | string | 옷 이름 |

## Add Clothing
- 옷을 추가한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/clothing?category={category_id}` | 옷 추가 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |


### Query String
| Name   | Type   | Description          | Mandatory |
| :------: | :------: | :----------: | :---------: |
| `category`  | integer | 추가하고자 하는 옷의 카테고리 id | Y |


### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `name` | string | 옷의 이름 | Y |

- 예시
```json
{
    "name": "기모 후드티"
}
```

### Response
| status code               | description                              |
| ------------------------- | ---------------------------------------- |
| 200 OK                    | 실시간 현재 날씨에 관한 정보를 반환한다. |
| 400 Bad Request           | Parameter 형식이 적합하지 않음      |
| 500 Internal Server Error | 서버 에러      |

### 성공 시 Response Body
- 해당하는 카테고리 ID의 옷 정보만 Response
```json
```json
{
    "clothingArray": [
        {
            "id": 1,
            "categoryId": 2,
            "name": "까만 후드티"
        },
        {
            "id": 3,
            "categoryId": 2,
            "name": "기모 후드티"
        }
    ],
    "code": 200,
    "message": "옷 추가 성공"
}
```