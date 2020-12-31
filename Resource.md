# Resource

### realTimeWeatherInfo 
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

  "hourlyWeatherInfo": {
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
| dailyWeatherInfo  | object | 일자별 날씨 정보 |
| hourlyWeatherInfo | object | 시간별 날씨 정보 |
  
  


  
  
### dailyWeatherInfo 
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
| regionInfo  | object | 지역 정보 |
| date | object | 오늘 일자 |
|temperatureInfo| object | 최저/최고 온도|

### hourlyWeatherInfo 
시간별 날씨 정보 개요  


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
| climateInfo | object | 기후 정보 |
  
  


### regionInfo 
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

### date 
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

### temperatureInfo 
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


### climateInfo 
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



