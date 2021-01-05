# Weather API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:| :---: |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/overview?lat={latitude}&lon={longitude}&code={code}&year={year}&month={month}&day={day}&hour={hour}` | 위치로 날씨 조회 |<ul><li>[ ] </li></ul>|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/forecast/hourly?code={code}&year={year}&month={month}&day={day}&hour={hour}` | 시작 시간 기준 24시간 이후까지의 시간 별 날씨 조회 |<ul><li>[ ] </li></ul>|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/forecast/daily?code={code}&year={year}&month={month}&day={day}` | 시작 일 기준 7일 이후까지의 일자 별 날씨 조회 |<ul><li>[ ] </li></ul>|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/daily/extra?code={code}&year={year}&month={month}&day={day}` | 일자의 상세(추가) 날씨 조회 |<ul><li>[ ] </li></ul>|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/overviews?keyword={keyword}&year={year}&month={month}&day={day}&hour={hour}` | 날씨 검색 |<ul><li>[ ] </li></ul>|

## Get Weather by Location
- 위치 정보 (위도, 경도, 행정 코드) 를 이용하여 날씨 조회

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/overview?lat={latitude}&lon={longitude}&code={code}&year={year}&month={month}&day={day}&hour={hour}` | 위치로 날씨 조회 |

### Header

```json
x-access-token: {"token"}
Content-Type: application/json
```

### Query String
| Name   | Type   | Description          | Mandatory |
| :------: | :------: | :--------------------: | :---------: |
| `lat`  | double | 위도 정보            | N        |
| `lon`  | double | 경도 정보            | N       |
| `code` | integer | 행정 코드 | N |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |
| `hour` | integer | 시간 (e.g., 22) | N |

### 성공 시 Response Body
```json
{
    "overviewWeather": {
        "dailyWeather": {
            "region": {
                "code": 123456,
                "name": "경기도 수원시"
            },
            "date": {
                "month": 12,
                "day": 31,
                "dayOfWeek": "목요일"
            },
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            }
        },

        "hourlyWeather": {
            "time": "오후 5시",
            "temperature": -4,
            "climate": {
                "iconId": 500,
                "description": "조금 흐리지만 따뜻함"
            },
            "pop": 30
        }
    },
    "message": "실시간 날씨 정보 반환 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| overviewWeather?   | object     | 실시간 날씨 정보를 담은 객체 |
| - dailyWeather | object | 일자별 날씨 정보 |
| -- region | object | 지역 정보 |
| --- code | integer | 해당 지역 행정 코드 |
| --- name | string | 지역 이름 |
| -- date | object | 오늘 일자 |
| --- month | integer | 월 |
| --- day | integer | 일 |
| --- dayOfWeek | string | 요일 |
| -- temperature | object | 최저/최고 온도 |
| --- maxTemp | integer | 최고 온도 |
| --- minTemp | integer  | 최저 온도 |
| hourlyWeather | object | 시간별 날씨 정보 |
| - time | string | 현재 시간 |
| - temperature | integer | 현재 기온 |
| - climate | object | 기후 정보 |
| -- iconId | integer | 기후 정보 ID|
| -- description | string | 기후 설명 text |
| - pop | integer | 강수 확률 |
| message | string | 상태 메세지 |

### 날씨 조회에 실패한 경우
- status code를 204로 보낼 것임
```json
{
    "overviewWeather": NULL,
    "message": "날씨 정보를 찾을 수 없음"
}
```


## Get Hourly Weather Forecast
- 시작 시간 기준 24시간 이후까지의 시간 별 날씨 조회

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/forecast/hourly?code={code}&year={year}&month={month}&day={day}&hour={hour}` | 시작 시간 기준 24시간 이후까지의 시간 별 날씨 조회 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |
| `hour` | integer | 시간 (e.g., 22) | Y |

### 성공 시 Response Body
- hourlyWeatherArray 안의 time 형식에 주의!
```json
{
    "hourlyWeatherArray": [
        {
            "time": "17시",
            "temperature": -4,
            "climate": {
                "iconId": 16,
                "description" : "조금 흐리지만 따뜻함"
            },
            "pop": 30
        },
        ...
    ],
    "message": "시간 별 날씨 조회 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| hourlyWeatherArray? | array | 시간별 날씨 정보 |
| - time | string | 시간 정보 |
| - temperature | integer | 시간별 온도 |
| - climate | object | 시간별 기후 |
| -- iconId | integer | 기후 id |
| -- description | string | 기후 묘사 |
| - pop | integer | 강수 확률 |
| message | string | 상태 메세지 |

### 날씨 조회에 실패한 경우
- status code를 204로 보낼 것임
```json
{
    "hourlyWeatherArray": NULL,
    "message": "날씨 정보를 찾을 수 없음"
}
```


## Get Daily Weather Forecast
- 시작 일 기준 7일 이후까지의 일자 별 날씨를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/forecast/daily?code={code}&year={year}&month={month}&day={day}` | 시작 일 기준 7일 이후까지의 일자 별 날씨 조회 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |

### 성공 시 Response Body
```json
{
    "dailyWeatherArray": [
        {
             "time": "오후 5시",
             "temperature": {
                 "maxTemp": 4,
                 "minTemp": -3
             },
             "climate": {
      	         "iconId": 16,
                 "description": "조금 흐리지만 따뜻함"
             }
        },
        ...
    ],
    "message": "일자 별 날씨 조회 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| dailyWeatherArray | array | 주간 날씨 정보 |
| - time | integer | 일 |
| - temperature | string | 요일 |
| -- maxTemp | integer | 최고 온도 |
| -- minTemp | integer | 최저 온도 |
| - climate | object | 온도 정보 |
| -- iconId | integer | 최대 온도 |
| -- description | integer | 최저 온도 |
| message | string | 상태 메세지 |

### 날씨 조회에 실패한 경우
- status code는 207으로 보낼 것임
- 없는 날짜의 부분만 NULL로 감
```json
{
    "dailyWeatherArray": [
        NULL,
        {
            "time": "오후 5시",
            "temperature": {
                "maxTemp": 4,
                "minTemp": -3
            },
            "climate": {
      	        "iconId": 16,
                "description": "조금 흐리지만 따뜻함"
            }
        },
        ...       
    ],
    "message": "일부 날씨 정보 없음"
}
```

## Get Extra Weather 
- 상세 날씨 (강수량, 습도, 풍속) 정보를 조회한다.

| 메소드 | 경로 | 설명 |
| :---: | :---: | :---: |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/daily/extra?code={code}&year={year}&month={month}&day={day}` | 일자의 상세(추가) 날씨 조회 |<ul><li>[ ] </li></ul>| 

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |

### 성공 시 Response Body
```json
{ 
    "extraWeather": {
        "rain": {
            "value": 30,
            "rating": 3
        },
        "humidity": {
            "value": 60,
            "rating": 2
        },
        "wind": {
            "value": 3.5,
            "rating": 1
        }
    },
    "message": "상세 날씨 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| extraWeather | object | 상세 날씨 정보 |
| - rain | object | 강수 정보 |
| -- value | integer | 강수량 |
| -- rating | integer | 강수 정도 (1:적게옴 ~ 5:많이옴) |
| - humidity | integer | 습도 정보 |
| -- value | integer | 습도 값 |
| -- rating | integer | 습도 정도 (1:안습함 ~ 5:많이습함) |
| - wind | object | 바람 정보 |
| -- value | double | 풍속 (소수점 한자리)|
| -- rating | integer | 바람 정도 (1:안붐 ~ 5:많이붐) |

## Search Weather 
- 주소 이름을 통해 검색한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather/overviews?keyword={keyword}&year={year}&month={month}&day={day}&hour={hour}` | 날씨 검색 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `keyword` | string | 지역 이름 | Y |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |
| `hour` | integer | 시간 (e.g., 22) | Y |

### 성공 시 Response Body
```json
{
    "overviewWeatherArray": [
        {
            "dailyWeather": {
                "region": {
                    "code": 123456,
                    "name": "경기도 수원시"
                },
                "date": {
                    "month": 12,
                    "day": 31,
                    "dayOfWeek": "목요일"
                },
                "temperature": {
                    "maxTemp": 4,
                    "minTemp": -3
                }
            },

           "hourlyWeather": {
               "time": "오후 5시",
               "temperature": 4,
               "climate": {
                   "iconId": 15,
                   "description": "조금 흐리지만 따뜻함"
               },
               "pop": 30
           }
        },
        ...
     ],
    "message": "검색 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| overviewWeatherArray | array | 실시간 날씨 정보 리스트 |
| - dailyWeather | object | 일자별 날씨 정보 개요 |
| -- region | object | 지역 정보 |
| --- code | integer | 해당 지역 행정 코드 |
| --- name | string | 지역 이름 |
| -- date | object | 날짜 정보 |
| --- month | integer | 월 |
| --- day | integer | 일 |
| --- dayOfWeek | string | 요일 |
| -- temperature | object | 온도 정보 |
| --- maxTemp | integer | 최대 온도 |
| --- minTemp | integer | 최저 온도 |
| - hourlyWeather | object | 현재 시간 날씨 정보 개요 |
| -- time | string | 현재 시간 |
| -- temperature | integer | 현재 기온 |
| -- climate | object | 기후 정보 |
| --- iconId | integer | 기후 정보 ID |
| --- description | string | 기후 설명 text | 
| -- pop | integer | 강수 확률 |
| message | string | 상태 메세지 |
