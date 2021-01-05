# Weathy API
| 메소드 | 경로 | 설명 | 구현 여부 |
|:---:|---|:---:| :---: |
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/weathy/recommend?code={code}&year={year}&month={month}&day={day}` | 추천된 웨디 조회 |<ul><li>[ ] </li></ul>|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/detail?year={year}&month={month}&day={day}` | 웨디 조회 |<ul><li>[ ] </li></ul>|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/weathy?year={year}&month={month}&day={day}` | 웨디 기록 |<ul><li>[ ] </li></ul>|
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id/weathy/:weathy-id` | 웨디 기록 수정 |<ul><li>[ ] </li></ul>|
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/weathy/:weathy-id` | 웨디 기록 삭제 |<ul><li>[ ] </li></ul>|

## Get Recommended Weathy
- 일자의 추천 웨디를 조회한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/weathy/recommend?code={code}&year={year}&month={month}&day={day}` | 추천 웨디 조회 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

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
    "weathy": {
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
            },
            "pop": 30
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
    },
    "message": "추천 웨디 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| weathy? | object | 웨디 정보 |
| - dailyWeather | object | 과거에 기록된 그날의 날씨 |
| -- region | object | 지역 정보 |
| --- code | integer | 행정 코드 |
| --- name | string | 지역 이름 |
| -- date | object | 날짜 정보 |
| --- month | integer | 월 |
| --- day | integer | 일 |
| --- dayOfWeek | string | 요일 |
| -- temperature | object | 온도 정보 |
| --- maxTemp | integer | 최고 온도 |
| --- minTemp | integer | 최저 온도 |
| - hourlyWeather | object | 그 시간의 날씨 |
| -- climate | object | 기후 정보 |
| --- iconId | integer | 아이콘 id |
| --- description | string | 기후 설명 |
| -- pop | integer | 강수 확률 |
| - closet | object | 옷 정보 리스트 |
| -- top | object | 상의 정보 |
| --- categoryId | integer | 카테고리 id |
| --- clothes | object | 옷 정보 |
| ---- id | integer | 옷 id |
| ---- name | string | 옷 이름 |
| -- bottom | object | 하의 정보 |
| -- outer | object | 외투 정보 |
| -- etc | object | 기타 정보 |
| - stampId | integer | 기록한 이모지 |
| - feedback | string | 입력한 상세 정보 |
| message | string | 상태 메시지 |

## Get Weathy
- 특정 날짜의 웨디를 조회한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#008000](https://via.placeholder.com/15/008000/000000?text=+) GET | `~/users/:user-id/calendar/detail?year={year}&month={month}&day={day}` | 웨디 조회 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |

### Query string
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 10) | Y |

### 웨디 정보가 있음
```json
{
    "weathy": {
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
            },
            "pop": 30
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
    },
    "message": "웨디 기록 조회 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| weathy? | object | 웨디 정보 |
| - dailyWeather | object | 과거에 기록된 그날의 날씨 |
| -- region | object | 지역 정보 |
| --- code | integer | 행정 코드 |
| --- name | string | 지역 이름 |
| -- date | object | 날짜 정보 |
| --- month | integer | 월 |
| --- day | integer | 일 |
| --- dayOfWeek | string | 요일 |
| -- temperature | object | 온도 정보 |
| --- maxTemp | integer | 최고 온도 |
| --- minTemp | integer | 최저 온도 |
| - hourlyWeather | object | 그 시간의 날씨 |
| -- climate | object | 기후 정보 |
| --- iconId | integer | 아이콘 id |
| --- description | string | 기후 설명 |
| -- pop | integer | 강수 확률 |
| - closet | object | 옷 정보 리스트 |
| -- top | object | 상의 정보 |
| --- categoryId | integer | 카테고리 id |
| --- clothes | object | 옷 정보 |
| ---- id | integer | 옷 id |
| ---- name | string | 옷 이름 |
| -- bottom | object | 하의 정보 |
| -- outer | object | 외투 정보 |
| -- etc | object | 기타 정보 |
| - stampId | integer | 기록한 이모지 |
| - feedback | string | 입력한 상세 정보 |
| message | string | 상태 메시지 |

### 웨디 정보가 없음
```json
{
    "weathy": NULL,
    "message": "웨디 정보가 없음"
}
```

## Record Weathy
- 웨디를 기록한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#ffa500](https://via.placeholder.com/15/ffa500/000000?text=+) POST | `~/users/:user-id/weathy?year={year}&month={month}&day={day}` | 웨디 기록 |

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
| `year` | integer | 연도 (e.g., 2021) | Y |
| `month` | integer | 월 (e.g., 12) | Y |
| `day` | integer | 일 (e.g., 30) | Y |

### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`code`| integer | 행정 코드 | Y |
|`clothes`| array | 옷 ID들의 리스트 | Y |
|`stampId`| integer | 기록한 이모지 | Y |
|`feedback`| string | 입력한 상세 정보 | N |

- 예시
```json
{
    "code": 123456,
    "clothes": [ 1, 3, 5, 6],
    "stampId": 2,
    "feedback": ""
}
```
### 성공 시 Response Body
```json
{
    "message": "웨디 기록 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| message | string | 상태 메시지 |


### 중복된 날짜 혹은 날씨를 가져올 수 없는 날짜에 Weathy를 작성한 경우
```json
{
    "message": "잘못된 날짜에 Weathy 작성"
}
```


## Modify Weathy
- 웨디 기록을 수정한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#0000ff](https://via.placeholder.com/15/0000ff/000000?text=+) PUT | `~/users/:user-id/weathy/:weathy-id` | 웨디 기록 수정 |

### Header

```json
x-access-token: {"token"}
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
| `user-id` | integer | 유저 고유 식별자 | Y |
| `weathy-id` | integer | 웨디 id | Y |


### Body
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`code`| integer | 행정 코드 | Y |
|`clothes`| array | 옷 ID들의 리스트 | Y |
|`stampId`| integer | 기록한 이모지 | Y |
|`feedback`| string | 입력한 상세 정보 | N |

- 예시
```json
{
    "code": 123456,
    "clothes": [ 1, 3, 5, 6],
    "stampId": 2,
    "feedback": ""
}
```

### 성공 시 Response Body
```json
{
    "message": "웨디 기록 수정 완료"
}
```
| Name | Type | Description |
| --- | --- | --- |
| message | string | 상태 메시지 |


## Delete Weathy
- 웨디 기록을 삭제한다

| 메소드 | 경로 | 설명 |
|:---:|---|:---:|
|![#ff0000](https://via.placeholder.com/15/ff0000/000000?text=+) DELETE | `~/users/:user-id/weathy/:weathy-id` | 웨디 기록 삭제 |

### Header
```json
x-access-token: {"token"}
Content-Type: application/json
```

### Path Parameter
| Name | Type | Description | Mandatory |
| :---: | :---: | :---: | :---: |
|`user-id`| integer | 유저 고유 식별자 | Y |
|`weathy-id` | integer | 웨디 id | Y |

### 성공 시 Response Body
```json
{
    "message": "웨디 기록 삭제 성공"
}
```

| Name | Type | Description |
| --- | --- | --- |
| message | string | 상태 메시지 |