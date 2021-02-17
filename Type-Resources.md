## Outline
- [OverviewWeather](#overviewweather)
  - [Region](#region)
    - int (code)
    - string (name)
  - [DailyWeather](#dailyweather)
    - [Date](#date)
      - int (year)
      - int (month)
      - int (day)
      - string (dayOfWeek)
    - [HighLowTemp](#highlowtemp) (temperature)
      - int (maxTemp)
      - int (minTemp)
  - [HourlyWeather](#hourlyweather)
    - string (time)
    - int (temperature)
    - [Climate](#climate)
      - int (iconId)
      - string (description)
    - int (pop)

- [DailyWeatherWithClimate](#dailyweatherwithclimate)
  - [Date](#date)
    - int (year)
    - int (month)
    - int (day)
    - string (dayOfWeek)
  - [HighLowTemp](#highlowtemp) (temperature)
    - int (maxTemp)
    - int (minTemp)
  - [Climate](#climate)
    - int (iconId)

- [ExtraWeather](#extraweather)
  - [Factor\<type\>](#factortype) (rain, humidity, wind)
    - type (value)
    - int (rating)

- [User](#user)
  - int (id)
  - string (nickname)

- [Weathy](#weathy)
  - [DailyWeather](#dailyweather)
  - [HourlyWeather](#hourlyweather)   // climate 만 사용
  - [ClothesListByCategory](#clotheslistbycategory)
    - List\<Clothes\> (top, bottom, outer, etc)
      - [Clothes](#clothes)
        - int (id)
        - int (categoryId)
        - string (name)

- [WeathyOverview](#weathyoverview)
  - int (id)
  - int (stampId)
  - [HighLowTemp](#highlowtemp)

- [calendarOverview](#calendaroverview)
  - int (id)
  - int (stampId)
  - int (iconId)
  - [HighLowTemp](#highlowtemp)

- [closet](#closet)
  - [top](#top)
  - bottom
  - outer
  - etc

- [top](#top) / bottom / outer / etc
  - int (categoryId)
  - List\<Clothes\> 
    - [Clothes](#clothes)
      - int (id)
      - string (name)

---
### OverviewWeather 
날씨 정보 개요  

#### example
```json
{
    "region": {
        "code": 123456,
        "name": "경기도 수원시"
    },
    "dailyWeather": {
        "date": {
            "year": 2020,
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
| Type | Name | Description |
| --- | --- | --- |
| [Region](#region) | region | 지역 정보 |
| [DailyWeather](#dailyweather) | dailyWeather | 일자 날씨 정보 |
| [HourlyWeather](#hourlyweather) | hourlyWeather | 시간 날시 정보 |

---  
### DailyWeather
일자별 날씨 정보 개요  

#### example
```json
{
    "date": {
        "year": 2020,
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

| Type | Name | Description |
| --- | --- | --- |
| [Date](#date) | date | 날짜 정보 |
| [HighLowTemp](#highlowtemp) | temperature | 온도 정보 |

---
### HourlyWeather 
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

| Type | Name | Description |
| --- | --- | --- |
| string | time | 시간 |
| int | temperature | 기온 |
| [Climate](#climate) | climate | 기후 정보 |
| int | pop | 강수 확률 |
  
---
### Region 
지역 정보  

#### example
```json
{
  "code": 123456,
  "name": "경기도 수원시"
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | code | 행정 코드 |
| string | name | 지역 이름 |

---
### Date 
날짜 정보 

#### example
```json
{
  "month": 12,
  "day": 31,
  "dayOfWeek": "목" 
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | month | 월 |
| int | day | 일 |
| string | dayOfWeek | 요일 |

---
### HighLowTemp
온도 정보 (최고/최저)

#### example
```json
{
  "maxTemp": 4,
  "minTemp": -3
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | maxTemp | 최고 온도 |
| int | minTemp | 최저 온도 |

---
### Climate 
기후 정보 

#### example
```json
{
  "id": 2312,
  "description": "조금 흐리지만 따뜻함"
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | id | 기후 정보 id |
| string | description | 기후 묘사 text |

--- 

### DailyWeatherWithClimate
DailyWeather의 정보들에 climate이 추가된 형태

#### example
```json
{
    "date": { ... },
    "temperature": { ... },
    "climate": {
        "iconId": 16
    }
}
```

| Type | Name | Description |
| --- | --- | --- |
| [Date](#date) | date | 날짜 정보 |
| [HighLowTemp](#highlowtemp) | temperature | 온도 정보 |
| climate | climate | 기후 정보 |
| - iconId | 

### ExtraWeather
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

| Type | Name | Description |
| --- | --- | --- |
| [Factor\<int\>](#factortype) | rain | 강수 정보 |
| [Factor\<int\>](#factortype) | humidity | 습도 정보 |
| [Factor\<float\>](#factortype) | wind | 바람 정보 |

---

### Factor\<type\>
추가 기상요소 (강수, 습도, 바람)

#### example
```json
{
    "value": 30,
    "rating": 3
}
```

| Type | Name | Description |
| --- | --- | --- |
| type | value | 양 |
| int | rating | 정도 |

---
### User 
유저 정보 

#### example
```json
{
  "id": 2312,
  "nickname": "홍길동"
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | id | 유저 식별자 |
| string | nickname | 닉네임 |

---

### Weathy 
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

| Type | Name | Description |
| --- | --- | --- |
| [DailyWeather](#dailyweather) | dailyWeather | 일자 날씨 정보 |
| [HourlyWeather](#hourlyweather) | hourlyWeather | 시간 날씨 정보 |
| [ClothesListByCategory](#clotheslistbycategory) | closet | 옷장 정보 |
| int | stampId | 이모지 종류 |
| string | feedback | 상세 피드백 |


---

### ClothesListByCategory
옷 정보 clothes 들의 category로 분류된 list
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

| Type | Name | Description |
| --- | --- | --- |
| List\<[Clothes](#clothes)\>| top | 상의 정보 |
| List\<[Clothes](#clothes)\>| bottom | 하의 정보 |
| List\<[Clothes](#clothes)\>| outer | 외투 정보 |
| List\<[Clothes](#clothes)\>| etc | 기타 정보 | 

---

### WeathyOverview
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

| Type | Name | Description |
| --- | --- | --- |
| int | id | 웨디 id |
| int | stampId | 이모지 종류 |
| [HighLowTemp](#highlowtemp) | temperature | 온도 정보 |

---

### CalendarOverview
캘린더에 표시되는 일자별 정보

### example
```json
{
    "id": 1,
    "stampId": 3,
    "iconId": 16,
    "temperature": {
        "maxTemp": 4,
        "minTemp": -3
    }
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | id | 웨디 id |
| int | stampId | 이모지 종류 |
| int | iconId | 날씨 아이콘 id |
| [HighLowTemp](#highlowtemp) | temperature | 온도 정보 |

---

### closet
옷장 정보

### example
```json 
{
    "top": { ... },
    "bottom": { ... },
    "outer": { ... },
    "etc": { ... }
}
```

| Type | Name | Description |
| --- | --- | --- |
| object | [top](#top) | 상의 정보 |
| object | bottom | 하의 정보 |
| object | outer | 외투 정보 |
| object | etc | 기타 정보 |

---

### top
상의 정보 (bottom, outer, etc도 동일)

### example
```json
{
   "category": 1,
   "clothes": [
       {
           "id": 1,
           "name": "까만 후드티"
       },
       ...
  ]
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | category | 카테고리 id |
| List\<[clothes](#clothes)\> | clothes | 옷 정보 list |

---

### clothes
옷 정보

### example
```json
{
    "id": 1,
    "name": "까만 후드티"
}
```

| Type | Name | Description |
| --- | --- | --- |
| int | id | 옷 id |
| string | name | 옷 이름 |

---