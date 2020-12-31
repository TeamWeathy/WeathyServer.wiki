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
