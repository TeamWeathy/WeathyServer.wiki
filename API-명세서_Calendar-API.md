# Calendar API
| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/detail?year={year}&month={month}&day={day}` | 웨디 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?year={year}&month={month}` | 캘린더 월 조회 |

## Get Weathy
- 그 날 기록된 웨디를 조회 (캘린더에서)

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/detail?year={year}&month={month}&day={day}` | 웨디 조회 |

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
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 10) | Y |

### 웨디 정보가 있음

| status code               | 
| ------------------------- | 
| 200 OK                    | 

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
| message | string | 상태 메시지 |

### 웨디 정보가 없음

| status code               |
| ------------------------- |
| 200 OK                    | 

```json
{
    "weathy": NULL,
    "message": "웨디 정보가 없음"
}
```


## Get Monthly Calendar
- 캘린더 '월' 조회

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?year={year}&month={month}` | 캘린더 월 조회 |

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
| `year` | integer | 년도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |

### 성공 시 Response Body
| status code               | description |
| ------------------------- | --- |
| 200 OK                    | 캘린더 정보 리스트 반환 |

```json
{
    "calendarList": [
        {
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            }
        }
    ],
    "message": "캘린더 월 정보 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| calendarList | array | 캘린더 정보들의 array |
| - temperature | object | 온도 정보 |
| -- maxTemp | integer | 최고 온도 |
| -- minTemp | integer | 최저 온도 |
| message | string | 상태 메시지 |
