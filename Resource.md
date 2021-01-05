## Outline
- [overviewWeather](#overviewweather)
  - [dailyWeather](#dailyweather)
    - [region](#region)
      - code
      - name
    - [date](#date)
      - month
      - day
      - dayOfWeek
    - [temperature](#temperature)
      - maxTemp
      - minTemp
  - [hourlyWeather](#hourlyweather)
    - time
    - temperature
    - [climate](#climate)
      - iconId
      - description
    - pop

- [extraWeather](#extraweather)
  - [rain](#rain)
    - value
    - rating
  - [humidity](#humidity)
    - value
    - rating
  - [wind](#wind)
    - value
    - rating

- [user](#user)
  - id
  - nickname

- [weathy](#weathy)
  - [dailyWeather](#dailyweather)
  - [hourlyWeather](#hourlyweather)   // climate 만 사용
  - [closet](#closet)
    - top
      - categoryId
      - clothes
       - id
       - name
    - bottom { // top과 동일 }
    - outer { // top과 동일 }
    - etc { // top과 동일 }

- [weathyOverview](#weathyoverview)
  - id
  - stampId
  - [temperature](#temperature)

---
### overviewWeather 
실시간 날씨 정보 개요  

#### example
```json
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
        "temperature": -4,
        "climate": {
            "iconId": 16,
            "description": "조금 흐리지만 따뜻함"
        },
        "pop": 30
    }
}
```

| Name              | Type   | Description      |
| --------------------- | ------ | -------------------------------- |
| [dailyWeather](#dailyweather)  | object | 일자별 날씨 정보 |
| [hourlyWeather](#hourlyweather) | object | 시간별 날씨 정보 |
  
---  
### dailyWeather
일자별 날씨 정보 개요  

#### example
```json
{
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
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| [region](#region)  | object | 지역 정보 |
| [date](#date) | object | 오늘 일자 |
| [temperature](#temperature)| object | 최저/최고 온도 |

---
### hourlyWeather 
현재 시간 날씨 정보 개요  


#### example
```json
{
    "time": "오후 5시",
    "temperature": -4,
    "climate": {
        "id": 16,
        "description": "조금 흐리지만 따뜻함"
    },
    "pop": 30
}
```

| Name              | Type   | Description      |
| --------------------- | ------ | -------------------------------- |
| time  | string | 현재 시간 |
| temperature | integer | 현재 기온 |
| [climate](#climate) | object | 기후 정보 |
| pop | integer | 강수 확률 |
  
---
### region 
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

---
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

---
### temperature 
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

---
### climate 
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

--- 

### extraWeather
상세 날씨 정보

#### example
```json
{
    "rain": {
        "value": 30,
        "rating": 3
    },
    "humidity": {
        "value": 60,
        "rating": 2,
    },
    "wind": {
        "value": 3.5,
        "rating": 1
    }
}
```

| Name | Type | Description |
| --- | --- | --- |
| [rain](#rain) | object | 강수 정보 |
| [humidity](#humidity) | object | 습도 정보 |
| [wind](#wind) | object | 바람 정보 |

---

### rain
강수 정보

#### example
```json
{
    "value": 30,
    "rating": 3
}
```

| Name | Type | Description |
| --- | --- | --- |
| value | integer | 강수량 |
| rating | integer | 강수 정도 (1:적게옴 ~ 5:많이옴) |

--- 

### humidity
습도 정보

#### example
```json
{
    "value": 60,
    "rating": 2
}
```

| Name | Type | Description |
| --- | --- | --- |
| value | integer | 습도 값 |
| rating | integer | 습도 정도 (1:안습함 ~ 5:많이습함) |

--- 

### wind
바람 정보

#### example
```json
{
    "value": 3.5,
    "rating": 1
}
```

| Name | Type | Description |
| --- | --- | --- |
| value | double | 풍속 (소수점 한자리) |
| rating | integer | 바람 정도 (1:안붐 ~ 5:많이붐) |

---
### user 
유저 정보 

#### example
```json
{
  "id": 2312,
  "nickname": "홍길동"
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| id  | integer | 유저 식별자 (기기 id) |
| nickname | string | 유저 별명 |

---

### weathy 
기록되는 웨디 정보

#### example
```json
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
        "climate": {
            "iconId": 16,
            "description": "조금 흐리지만 따뜻함"
        }
    },
    "closet": {
       "top": {
           "categoryId": 1,
               "clothes": [
                   {
                       "id": 1,
                       "name": "까만 후드티"
                   },
                   ...
               ]
       },
       "bottom": { ... },
       "outer": { ... },
       "etc": { ... }
    },
    "stampId": 1,
    "feedback": "목도리를 하고 나갈 걸 그랬어요"
}
```

| Name              | Type   | Description      |
| ----------------- | ------ | ------------ |
| [dailyWeather](#dailyweather) | object | 일자별 날씨 정보 |
| - [region](#region) | object | 지역 정보 |
| -- code | integer | 행정 코드 |
| -- name | string | 지역 이름 |
| - [date](#date) | object | 날짜 정보 |
| -- month | integer | 월 |
| -- day | integer | 일 |
| -- dayOfWeek | string | 요일 |
| - [temperature](#temperature) | object | 온도 정보 |
| -- maxTemp | integer | 최고 온도 |
| -- minTemp | integer | 최저 온도 |
| [hourlyWeather](#hourlyweather) | object | 시간별 날씨 정보 |
| - [climate](#climate) | object | 기후 정보 |
| -- iconId | integer | 아이콘 id |
| -- description | string | 기후 설명 |
| [closet](#closet) | object | 옷 정보 리스트 |
| - top | object | 상의 정보 |
| -- categoryId | integer | 카테고리 id |
| -- clothes | object | 옷 정보 |
| --- id | integer | 옷 id |
| --- name | string | 옷 이름 |
| - bottom | object | 하의 정보 |
| - outer | object | 외투 정보 |
| - etc | object | 기타 정보 |
| stampId | integer | 사용자가 기록한 이모지 id |
| feedback | string | 사용자 피드백 |
---

### closet
옷 정보 clothes 들의 array
category에는 top(상의), bottom(하의), outer(외투), etc(기타) 가 있음.

#### example
```json
{
    "top": {
        "categoryId": 1,
        "clothes": [
            {
                "id": 1,
                "name": "까만 후드티"
            },
            ...
        ]
    },
    "bottom": { ... },
    "outer": { ... },
    "etc": { ... }
}
```

| Name | Type | Description |
| --- | --- | --- |
| top | object | 상의 정보 |
| - categoryId | integer | 카테고리 id |
| - clothes | object | 옷 정보 |
| -- id | integer | 옷 id |
| -- name | string | 옷 이름 |
| bottom | object | 하의 정보 |
| - categoryId | integer | 카테고리 id |
| - clothes | object | 옷 정보 |
| -- id | integer | 옷 id |
| -- name | string | 옷 이름 |
| outer | object | 외투 정보 |
| - categoryId | integer | 카테고리 id |
| - clothes | object | 옷 정보 |
| -- id | integer | 옷 id |
| -- name | string | 옷 이름 |
| etc | object | 옷 정보 |
| - categoryId | integer | 카테고리 id |
| - clothes | object | 옷 정보 |
| -- id | integer | 옷 id |
| -- name | string | 옷 이름 |

---

### weathyOverview
간략 웨디 정보 (Get Monthly Calendar에 사용됨)

### example
```json
{
    "id": 3,
    "stampId": 1,
    "temperature": {
        "maxTemp": 4,
        "minTemp": -3
    }
}
```

| Name | Type | Description |
| --- | --- | --- |
| id | integer | 웨디 id |
| stampId | integer | 이모지 id |
| temperature | object | 온도 정보 |
| - maxTemp | integer | 최고 온도 |
| - minTemp | integer | 최저 온도 |