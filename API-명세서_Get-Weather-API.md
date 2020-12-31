## Get Weather API
- 메인 뷰에서 위도, 경도, 현재 시간을 이용해 현재 날씨에 관한 정보를 조회한다.

| 메소드 | 경로 | 설명 |
|:---:|:---:|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/currentWeather?lat={latitude}&lon={longitude}&time={currentTime}` | 현재 날씨 조회 |

### Request

```json
Content-Type: application/json
```

### Query String
| Name   | Type   | Description          | Mandatory |
| :------: | :------: | :--------------------: | :---------: |
| `lat`  | Double | 위도 정보            | Y         |
| `lon`  | Double | 경도 정보            | Y         |
| `time` | String | 'YYYY-MM-DD-HH' 형식의 현재 시간| Y         |

### Response
| status code               | description                              |
| :-------------------------: | :----------------------------------------: |
| 200 OK                    | 실시간 현재 날씨에 관한 정보를 반환한다. |
| 400 Bad Request           | Query string의 형식이 적합하지 않음      |
| 500 Internal Server Error | 서버 에러                                |


### 성공 시 Response Body
```json
{
    "realTimeWeatherInfo": {
        "dailyWeatherInfo": {
          "regionInfo": {
            "code": 123456,
            "name": "경기도 수원시"
          },
          "date": {
            "month": 12,
            "day": 31,
            "dayOfWeek": "목"
          },
          "temperatureInfo": {
            "maxTemp": 4,
            "minTemp": -3
          }
        },

        "currentWeatherInfo": {
          "time": "오후 5시",
          "temperature": -4,
          "climateInfo": {
            "id": 2312,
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
| realTimeWeatherInfo   | object of [realTimeWeatherInfo](#realtimeweatherinfo)      | 실시간 날씨 정보를 담은 객체 |
| code | integer | 상태 코드 |
| message | string | 상태 메세지 |


## 사용 Resource

### [ realTimeWeatherInfo ] 
실시간 날씨 정보 개요  

#### example
```json
{
  "dailyWeatherInfo": {
    "regionInfo": {
      "code": 123456,
      "name": "경기도 수원시"
    },
    "date": {
      "month": 12,
      "day": 31,
      "dayOfWeek": "목"
    },
    "temperatureInfo": {
      "maxTemp": 4,
      "minTemp": -3
    }
  },

  "currentWeatherInfo": {
    "time": "오후 5시",
    "temperature": -4,
    "climateInfo": {
      "id": 2312,
      "description": "조금 흐리지만 따뜻함"
    }
  }
}
```

| Name              | Type   | Description      |
| --------------------- | ------ | -------------------------------- |
| [dailyWeatherInfo](#dailyweatherinfo)  | object | 일자별 날씨 정보 |
| [currentWeatherInfo](#currentweatherinfo) | object | 시간별 날씨 정보 |
  

### [ dailyWeatherInfo ] 
일자별 날씨 정보 개요
  
#### example
```json
{
  "regionInfo": {
    "code": 123456,
    "name": "경기도 수원시"
  },
  "date": {
    "month": 12,
    "day": 31,
    "dayOfWeek": "목"
  },
  "temperatureInfo": {
    "maxTemp": 4,
    "minTemp": -3
  }
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| [regionInfo](#regioninfo)  | object | 지역 정보 |
| [date](#date) | object | 오늘 일자 |
|[temperatureInfo](#temperatureinfo)| object | 최저/최고 온도|

### [ currentWeatherInfo ]
현재 시간 날씨 정보 개요  


#### example
```json
{
  "time": "오후 5시",
  "temperature": -4,
  "climateInfo": {
    "id": 2312,
    "description": "조금 흐리지만 따뜻함"
  }
}
```

| Name              | Type   | Description      |
| --------------------- | ------ | -------------------------------- |
| time  | string | 현재 시간 |
| temperature | integer | 현재 기온 |
| [climateInfo](#climateinfo) | object | 기후 정보 |
  
### [ regionInfo ] 
지역 정보  

#### example
```json
{
  "code": 123456,
  "name": "경기도 수원시"
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| code  | integer | 해당 지역 행정 코드 |
| name | string | 지역 이름 |

### [ date ] 
날짜 정보 

#### example
```json
{
  "month": 12,
  "day": 31,
  "dayOfWeek": "목" 
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| month  | integer | 월 |
| day | integer | 일 |
| dayOfWeek | string | 요일 |

### [ temperatureInfo ]
온도 정보 

#### example
```json
{
  "maxTemp": 4,
  "minTemp": -3
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| maxTemp  | integer | 최대 온도 |
| minTemp | integer | 최저 온도 |
| dayOfWeek | string | 요일 |


### [ climateInfo ]
기후 정보 

#### example
```json
{
  "id": 2312,
  "description": "조금 흐리지만 따뜻함"
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| id  | integer | 기후 정보 ID |
| description | string | 기후 설명 text |


