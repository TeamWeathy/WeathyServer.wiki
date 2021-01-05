# Calendar API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?start={start_date}&end={end_date}` | 캘린더 월 조회 | <ul><li>[ ] </li></ul>|


## Get Monthly Calendar
- 캘린더 '월' 조회  

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?start={start_date}&end={end_date}` | 캘린더 월 조회 |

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
| `start` | date | YYYY-MM-DD 날짜 (e.g., 2020-11-30) | Y |
| `end` | date | YYYY-MM-DD 날짜 (e.g., 2021-01-02) | Y |

### 성공 시 Response Body
- 웨디 기록이 있는 날에는 weathyOverview가, 없는 날에는 null 이 weathyOverviewList에 담긴다.
```json
{
    "weathyOverviewList": [
        {
            "id": 1,
            "stampId": 3,
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            }        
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
| weathyOverviewList | array | weathyOverview들의 array |
| - id | integer | 웨디 id |
| - stampId | integer | 이모지 종류 |
| -- temperature | object | 날씨 정보 |
| --- maxTemp | integer | 최고 온도 |
| --- minTemp | integer | 최저 온도 |
| message | string | 상태 메시지 |
