# Calendar API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?year={year}&month={month}` | 캘린더 월 조회 | <ul><li>[ ] </li></ul>|


## Get Monthly Calendar
- 캘린더 '월' 조회  

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?year={year}&month={month}` | 캘린더 월 조회 |

### Header
```json
x-access-token: {"token"}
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
```json
{
    "calendarList": [
        {
            "maxTemp": 4,
            "minTemp": -3
        },
        {
            "maxTemp": 4,
            "minTemp": -3
        },
        null,
        null,
        ...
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
