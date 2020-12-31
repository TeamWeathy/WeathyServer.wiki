# API 명세서

## api list
- [Get weather api](#get-weather-api)


## Get weather Api



메인 뷰에서 현재 날씨에 관한 정보를 조회한다.



#### request

```http
GET ~/currentWeather?lat={latitude}&lon={longitude}&time={currentTime}

Content-Type: application/json
```



####Query String

| Name   | Type   | Description          | Mandatory |
| ------ | ------ | -------------------- | --------- |
| `lat`  | Double | 위도 정보            | Y         |
| `lon`  | Double | 경도 정보            | Y         |
| `time` | String | 'YYYY-MM-DD-HH' 형식 | Y         |





#### Response 

| status code               | description                              |
| ------------------------- | ---------------------------------------- |
| 200 OK                    | 실시간 현재 날씨에 관한 정보를 반환한다. |
| 400 Bad Request           | Query string의 형식이 적합하지 않음      |
| 500 Internal Server Error | 서버 에러                                |



성공일 때 response body는 JSON 형식이며 아래와 같다.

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



| Name               | Type                                                 | Description                |
| ------------------ | ---------------------------------------------------- | -------------------------- |
| dailyWeatherInfo   | object of [dailyWeatherInfo](#dailyweatherinfo)      | 하루 날씨 정보를 담은 객체 |
| currentWeatherInfo | object of [currentWeatherInfo](#currentweatherinfo)] | 현재 날씨 정보를 담은 객체 |





