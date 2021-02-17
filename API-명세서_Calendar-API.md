> 2021.02.17 CalendarOver에 climateIconId 추가  
> 2021.01.10 WeathyOverviewList -> CalendarOverviewList로 이름 변경

# Calendar API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?start={start_date}&end={end_date}` | 캘린더 월 조회 | <ul><li>[x] </li></ul>|


## Get Monthly Calendar
- 캘린더 '월' 조회  

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar?start={start_date}&end={end_date}` | 캘린더 월 조회 |

### Header
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `x-access-token` | string | 토큰 | Y |
| `Content-Type` | string | 반환받을 타입 | Y |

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
- 웨디 기록이 있는 날에는 calendarOverview가, 없는 날에는 null 이 calendarOverviewList에 담긴다.
```json
{
    "calendarOverviewList": [
        {
            "id": 1,
            "stampId": 3,
            "climateIconId": 16,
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

| Type | Name | Description |
| --- | --- | --- |
| List<CalendarOverview?> | calendarOverviewList |  |
| - CalendarOverview | | 캘린더에 표시되는 일자별 정보 |
| -- int | id | 웨디 id |
| -- int | stampId | 이모지 종류 |
| -- int | climateIconId | 날씨 아이콘 id |
| -- HighLowTemp | temperature |  |
| --- int | maxTemp | 최고 온도 |
| --- int | minTemp | 최저 온도 |
| string | message | 상태 메시지 |
