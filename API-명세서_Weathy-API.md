# Weathy API
| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/weathy?code={code}` | 오늘의 웨디 조회 |
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/weathy?date={date}` | 웨디 기록 |
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id/weathy?date={date}` | 웨디 기록 수정 |
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/weathy?date={date}` | 웨디 기록 삭제 |

## Get Today's Weathy
- 오늘의 웨디를 조회한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/weathy?code={code}` | 오늘의 웨디 조회 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 오늘의 웨디 정보를 반환한다 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "weathy": {
        "todayWeather": {
            "region": {
                "code": 123456,
                "name": "경기도 수원시"
            },
            "date": {
                "month": 12,
                "day": 31,
                "dayOfWeek": "목"
            },
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            }
        },
        "clothingArray": [
            {
                "id": 1,
                "categoryId": 2,
                "name": "까만 후드티"
            }
        ],
        "stampId": 1,
        "feedback": "목도리를 하고 나갈 걸 그랬어요"
    },
    "code": 200,
    "message": "오늘의 웨디 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| weathy | object | 웨디 정보 |
| - todayWeather | object | 과거에 기록된 그날의 날씨 |
| -- region | object | 지역 정보 |
| --- code | integer | 행정 코드 |
| --- name | string | 지역 이름 |
| -- date | object | 날짜 정보 |
| --- month | integer | 월 |
| --- day | integer | 일 |
| --- dayOfWeek | string | 요일 |
| -- temperature | object | 온도 정보 |
| --- maxTemp | integer | 최고 온도 |
| --- minTemp | integer | 최저 온도 |
| - clothingArray | array | 옷 정보 리스트 |
| -- id | integer | 옷 id |
| -- categoryId | integer | 카테고리 id |
| -- name | string | 옷 이름 |
| - stampId | integer | 기록한 이모지 |
| - feedback | string | 입력한 상세 정보 |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |


## Record Weathy
- 오늘의 웨디를 기록한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/weathy?date={date}` | 웨디 기록 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`user-id`| integer | 유저 고유 식별자 | Y |

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `date` | integer | YYYYMMDD 형식 날짜 | Y |

### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`code`| integer | 행정 코드 | Y |
|`clothes`| array | 옷 ID들의 리스트 | Y |
|`stampId`| integer | 기록한 이모지 | Y |
|`feedback`| string | 입력한 상세 정보 | |

- 예시
```json
{
    "code": 123456,
    "clothes": [ 1, 3, 5, 6],
    "stampId": 2,
    "feedback": ""
}
```

### Response
| status code               | description |
| ------------------------- | --- |
| 200 OK                    | 웨디 기록 (성공 여부 반환) |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러 |

### 성공 시 Response Body
```json
{
    "code": 200,
    "message": "웨디 기록 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |


## Modify Weathy
- 웨디 기록을 수정한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id/weathy?date={date}` | 웨디 기록 수정 |

### Request

```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `date` | integer | YYYYMMDD 형식 날짜 | Y |

### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`code`| integer | 행정 코드 | Y |
|`clothes`| array | 옷 ID들의 리스트 | Y |
|`stampId`| integer | 기록한 이모지 | Y |
|`feedback`| string | 입력한 상세 정보 | |

- 예시
```json
{
    "code": 123456,
    "clothes": [ 1, 3, 5, 6],
    "stampId": 2,
    "feedback": ""
}
```

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 웨디 기록 수정 (성공 여부 반환) |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "code": 200,
    "message": "웨디 기록 수정 완료"
}
```
| Name | Type | Description |
| --- | --- | --- |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |

## Delete Weathy
- 웨디 기록을 삭제한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/weathy?date={date}` | 웨디 기록 삭제 |

### Request
```json
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`user-id`| integer | 유저 고유 식별자 | Y |

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `date` | integer | YYYYMMDD 형식 날짜 정보 | Y |

### Response
| status code               | description |
| ------------------------- | --- |
| 200 OK                    | 웨디 삭제 (성공 여부 반환) |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러 |

### 성공 시 Response Body
```json
{
    "code": 200,
    "message": "웨디 기록 삭제 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |