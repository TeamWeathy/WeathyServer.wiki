# Clothing API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:| :---: |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/clothes` | 옷 정보 조회 |<ul><li>[ ] </li></ul>|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/clothes` | 옷 추가 |<ul><li>[ ] </li></ul>|
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/clothes` | 옷 삭제 |<ul><li>[ ] </li></ul>|

## Get Clothes Array
- 옷 정보를 조회한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/clothes` | 옷 정보 조회 |

### Request

```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |


### 성공 시 Response Body

```json
{
    "clothesArray": [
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
    "message": "옷 정보 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| clothesArray | array | 옷 정보들의 array |
| - id | integer | 옷 id |
| - categoryId | integer | 옷의 카테고리 id |
| - name | string | 옷 이름 |
| message | string | 상태 메시지 |

## Add Clothes
- 옷을 추가한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/clothes` | 옷 추가 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `category` | integer | 추가하고자 하는 옷의 카테고리 id | Y |
| `name` | string | 옷의 이름 | Y |


- 예시
```json
{
    "category": 2,
    "name": "기모 후드티"
}
```

### 성공 시 Response Body

- 추가한 옷과 같은 카테고리의 옷만 반환

```json
{
    "clothesArray": [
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
    "message": "옷 추가 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| clothesArray | array | 옷 정보들의 array |
| - id | integer | 옷 id |
| - categoryId | integer | 옷의 카테고리 id |
| - name | string | 옷 이름 |
| message | string | 상태 메시지 |

## Delete Multiple Clothes
- 선택된 모든 옷을 옷 정보 리스트에서 삭제한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/clothes` | 옷 삭제 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `clothes` | array | 삭제할 옷 id들이 담긴 list | Y |

- 예시
```json
{
    "clothes": [1, 4, 8]
}
```

### 성공 시 Response Body
```json
{
    "clothesArray": [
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
    "message": "옷 삭제 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| clothesArray | array | 옷 정보들의 array |
| - id | integer | 옷 id |
| - categoryId | integer | 옷의 카테고리 id |
| - name | string | 옷 이름 |
| message | string | 상태 메시지 |