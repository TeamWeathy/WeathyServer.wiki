# Weather API
| 메소드 | 경로 | 설명 |
|:---:|:---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/current-weather?lat={latitude}&lon={longitude}&time={current-time}` | 위도, 경도로 날씨 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/current-weather?code={code}&time={current-time}` | 행정코드로 날씨 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/hourly-weather?code={code}&time={current-time}` | 시간대별 날씨 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weekly-weather?code={code}&time={current-time}` | 주간 날씨 조회 |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weekly-weather?code={code}&time={current-time}` |  날씨 검색 |
## Get Weather by Coord
- 메인 뷰에서 위도, 경도, 현재 시간을 이용해 현재 날씨에 관한 정보를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/current-weather?lat={latitude}&lon={longitude}&time={current-time}` | 위도, 경도로 날씨 조회 |

### Request

```json
Content-Type: application/json
```

### Query String
| Name   | Type   | Description          | Mandatory |
| :------: | :------: | :--------------------: | :---------: |
| `lat`  | double | 위도 정보            | Y         |
| `lon`  | double | 경도 정보            | Y         |
| `time` | string | 'YYYY-MM-DD-HH' 형식의 현재 시간| Y         |

### Response
| status code               | description                              |
| ------------------------- | ---------------------------------------- |
| 200 OK                    | 실시간 현재 날씨에 관한 정보를 반환 |
| 400 Bad Request           | Query string의 형식이 적합하지 않음      |
| 500 Internal Server Error | 서버 에러                                |


### 성공 시 Response Body
```json
{
    "realTimeWeather": {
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

        "currentWeather": {
          "time": "오후 5시",
          "temperature": -4,
          "climate": {
            "id": 500,
            "description": "조금 흐리지만 따뜻함"
          }
        }
      },
   "code": 200,
   "message": "실시간 날씨 정보 반환 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| realTimeWeather   | object     | 실시간 날씨 정보를 담은 객체 |
| - todayWeather | object | 일자별 날씨 정보 |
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
| currentWeather | object | 시간별 날씨 정보 |
| - time | string | 현재 시간 |
| - temperature | integer | 현재 기온 |
| - climate | object | 기후 정보 |
| -- id | integer | 기후 정보 ID|
| -- description | string | 기후 설명 text |
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |


## Get Weather by Code
- 메인 뷰에서 행정코드, 시간을 이용하여 현재 날씨에 관한 정보를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/current-weather?code={code}&time={current-time}` | 행정코드로 날씨 조회 |

### Request
```json
Content-Type: application/json
```

### Query String
| Name   | Type    | Description          | Mandatory |
| :------: | :-------: | :--------------------: | :---------: |
| `code` | integer | 행정 코드            | Y         |
| `time` | string  | 'YYYY-MM-DD-HH' 형식의 현재 시간 | Y         |

### Response
| status code               | description                              |
| ------------------------- | ---------------------------------------- |
| 200 OK                    | 실시간 현재 날씨에 관한 정보를 반환 |
| 400 Bad Request           | Query string의 형식이 적합하지 않음      |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "realTimeWeather": {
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

        "currentWeather": {
          "time": "오후 5시",
          "temperature": -4,
          "climate": {
            "id": 500,
            "description": "조금 흐리지만 따뜻함"
          }
        }
      },
   "code": 200,
   "message": "실시간 날씨 정보 반환 성공"
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| realTimeWeather   | object | 실시간 날씨 정보를 담은 객체 |
| - todayWeather | object | 일자별 날씨 정보 개요 |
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
| - currentWeather | object | 현재 시간 날씨 정보 개요 |
| -- time | string | 현재 시간 |
| -- temperature | integer | 현재 기온 |
| -- climate | object | 기후 정보 |
| --- id | integer | 기후 정보 ID |
| --- description | string | 기후 설명 text | 
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |

## Get Hourly Weather
- 시간대별 날씨를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/hourly-weather?code={code}&time={current-time}` | 시간대별 날씨 조회 |

### header
```json
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |
| `time` | string | 'YYYY-MM-DD-HH' 형식의 현재 시간 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 시간대별 날씨 정보 반환 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "weather": {
        "hourlyWeatherArray": [
            {
                "time": "오후 5시",
                "temperature": -4,
                "climate": {
                    "id": 500,
                    "description" : "조금 흐리지만 따뜻함"
                }
            }
        ],
        "weeklyWeatherArray": [
            {
                "time": "오후 5시",
                "temperature": -4,
                "climate": {
         	    "id": 2312,
                    "description": "조금 흐리지만 따뜻함"
    	        }
            }
        ],
        "additionalWeather": {
             "precipitation": 0,
             "humidity": 65,
             "pm": 0
        }
    },
    "code": 200,
    "message": ""
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
|  weather   | object | 시간별 날씨 정보 |
| - hourlyWeatherArray | array | 시간별 날씨 정보 |
| -- temperature | integer | 시간별 온도 |
| -- climate | object | 시간별 기후 |
| --- id | integer | 기후 id |
| --- description | string | 기후 묘사 |
| - weeklyWeatherArray | array | 주간 날씨 정보 |
| -- time | integer | 일 |
| -- temperature | string | 요일 |
| -- climate | object | 온도 정보 |
| --- id | integer | 최대 온도 |
| --- description | integer | 최저 온도 |
| - additionalWeather | object | 추가 날씨 정보 |
| -- precipitation | integer | 강수량 |
| -- humidity | integer | 습도 |
| -- pm | integer | 미세먼지 수치 |
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |

## Get Weekly Weather
- 주간 날씨를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weekly-weather?code={code}&time={current-time}` | 주간 날씨 조회 |

### header
```json
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `code` | integer | 행정 코드 | Y |
| `time` | string | 'YYYY-MM-DD-HH' 형식의 현재 시간 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 주별 날씨 정보 반환 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    
    "weeklyWeatherArray": [
       {
            "time": "오후 5시",
            "temperature": -4,
            "climate": {
      	        "id": 2312,
                "description": "조금 흐리지만 따뜻함"
            }
       }
    ],
    "code": 200,
    "message": ""
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| weeklyWeatherArray | array | 주간 날씨 정보 |
| -- time | integer | 일 |
| -- temperature | string | 요일 |
| -- climate | object | 온도 정보 |
| --- id | integer | 최대 온도 |
| --- description | integer | 최저 온도 |
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |

## Search Weather 
- 주소를 통해 검색할 수 있다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/weather?keyword={keyword}&time={current-time}` | 날씨 검색 |

### header
```json
Content-Type: application/json
```

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `keyword` | string | 지역 이름 | Y |
| `current-time` | string | 'YYYY-MM-DD-HH' 형식의 현재 시간 | Y |

### Response
| status code               | description                              |
| ------------------------- | --- |
| 200 OK                    | 날씨 정보 반환 |
| 400 Bad Request           | Parameter 형식이 적합하지 않음     |
| 500 Internal Server Error | 서버 에러                                |

### 성공 시 Response Body
```json
{
    "realTimeWeatherArray": [
        {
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

           "currentWeather": {
              "time": "오후 5시",
              "temperature": -4,
              "climate": {
                "id": 500,
                "description": "조금 흐리지만 따뜻함"
            }
          }
        },
     ],
    "code": 200,
    "message": ""
}
```

| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| realTimeWeatherArray | array | 실시간 날씨 정보 리스트 |
| - todayWeather | object | 일자별 날씨 정보 개요 |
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
| - currentWeather | object | 현재 시간 날씨 정보 개요 |
| -- time | string | 현재 시간 |
| -- temperature | integer | 현재 기온 |
| -- climate | object | 기후 정보 |
| --- id | integer | 기후 정보 ID |
| --- description | string | 기후 설명 text | 
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |