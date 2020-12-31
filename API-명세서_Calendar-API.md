# Calendar API
| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/daily?date={date}` | 캘린더 일 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/monthly?month={month}` | 캘린더 월 조회 |

## Get Daily Calendar
- 캘린더 '일' 조회

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/daily?date={date}` | 캘린더 일 조회 |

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

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 그 날짜의 웨디 정보 반환 |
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
    "message": "웨디 기록 조회 성공"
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

## Get Monthly Calendar
- 캘린더 '월' 조회

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/monthly?month={month}` | 캘린더 월 조회 |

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
| `month` | integer | YYYYMM 형식 날짜 | Y |

### Response
| status code               | description |
| ------------------------- | --- |
| 200 OK                    | 캘린더 정보 리스트 반환 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러 |

### 성공 시 Response Body
```json
{
    "calendarList": [
        {
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            },
            "stampId": 2
        }
    ],
    "code": 200,
    "message": "캘린더 월 정보 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| calendarList | array | 캘린더 정보들의 array |
| - temperature | object | 온도 정보 |
| -- maxTemp | integer | 최고 온도 |
| -- minTemp | integer | 최저 온도 |
| - stampId | integer | 기록한 이모지 |
| code | integer | 상태 코드 |
| message | string | 상태 메시지 |
