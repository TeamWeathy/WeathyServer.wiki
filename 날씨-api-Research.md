# 기상청

## request

|항목명(국문)|	항목명(영문)|	항목크기	|항목구분|	샘플데이터	항목설명|
| -------------- | --------|----------|------------|--------------------------- |
|서비스키	|ServiceKey|	4|	필수|	-|	공공데이터포털에서 받은 인증키|
|페이지 번호	|pageNo	|4	|필수	|1	|페이지번호|
|한 페이지 결과 수	|numOfRows|	4|	필수|	10|	한 페이지 결과 수|
|응답자료형식|	dataType|	4|	옵션|	XML|	요청자료형식(XML/JSON)Default: XML|
|발표일자	base_date|	8|	필수|	20151201|	15년 12월 1일발표|
|발표시각|	base_time|	4|	필수|	0500|	05시 발표|
|예보지점 X 좌표	|nx	|2	|필수	|1	|예보지점 X 좌표값|
|예보지점 Y 좌표	|ny|	2|	옵션|	1|	예보지점의 Y 좌표값|


nx, ny 키 excel 파일에 정의되어있음
## response
| 요소|값|
| -------------- | ------------------------------------------------------------ |
| 강수확률       | %                                                            |
| 강수형태       | 없음(0), 비(1), 비/눈(2), 눈(3), 소나기(4), 빗방울(5), 빗방울/눈날림(6), 눈날림(7) |
| 6시간 강수량   | 범주 (1 mm)                                                  |
| 습도           | %                                                            |
| 6시간 신적설   | 범주(1 cm)                                                   |
| 하늘상태       | 코드값                                                       |
| 3시간 기온     | ℃                                                            |
| 아침 최저기온  | ℃                                                            |
| 낮 최고기온    | ℃                                                            |
| 풍속(동서성분) | m/s                                                          |
| 풍속(남북성분) | m/s                                                          |
| 파고           | M                                                            |
| 풍향           | m/s                                                          |
| 풍속           | m/s                                                          |


## 사용 승인법  
  
공공데이터포털 : https://data.go.kr/index.do , 동네예보 서비스 활용신청

## 샘플 코드

```javascript
/* NodeJs 샘플 코드 */


var request = require('request');

var url = 'http://apis.data.go.kr/1360000/VilageFcstInfoService/getUltraSrtNcst';
var queryParams = '?' + encodeURIComponent('ServiceKey') + '=서비스키'; /* Service Key*/
queryParams += '&' + encodeURIComponent('pageNo') + '=' + encodeURIComponent('1'); /* */
queryParams += '&' + encodeURIComponent('numOfRows') + '=' + encodeURIComponent('10'); /* */
queryParams += '&' + encodeURIComponent('dataType') + '=' + encodeURIComponent('JSON'); /* */
queryParams += '&' + encodeURIComponent('base_date') + '=' + encodeURIComponent('20151201'); /* */
queryParams += '&' + encodeURIComponent('base_time') + '=' + encodeURIComponent('0600'); /* */
queryParams += '&' + encodeURIComponent('nx') + '=' + encodeURIComponent('18'); /* */
queryParams += '&' + encodeURIComponent('ny') + '=' + encodeURIComponent('1'); /* */

request({
    url: url + queryParams,
    method: 'GET'
}, function (error, response, body) {
    //console.log('Status', response.statusCode);
    //console.log('Headers', JSON.stringify(response.headers));
    //console.log('Reponse received', body);
});
```


사용 시 클라이언트에서 보내준 좌표값 또는 도시명의로 nx, ny 검색 후 사용하는 로직 필요  
  
바로 전날 기준으로 데이터 개수만큼 보여줌 과거 날짜 사용 불가

최대 1일전 관측 시간대: 0200, 0500, 0800, 1100, 1400, 1700, 2000, 2300 (1일 8회)  

3시간단위로 위 response 15개가 나타남  

ex)



# Open weather



## response

```json
 {"coord": { "lon": 139,"lat": 35},
     "weather": [
       {
         "id": 800,
         "main": "Clear",
         "description": "clear sky",
         "icon": "01n"
       }
     ],
     "base": "stations",
     "main": {
       "temp": 281.52,
       "feels_like": 278.99,
       "temp_min": 280.15,
       "temp_max": 283.71,
       "pressure": 1016,
       "humidity": 93
     },
     "wind": {
       "speed": 0.47,
       "deg": 107.538
     },
     "clouds": {
       "all": 2
     },
     "dt": 1560350192,
     "sys": {
       "type": 3,
       "id": 2019346,
       "message": 0.0065,
       "country": "JP",
       "sunrise": 1560281377,
       "sunset": 1560333478
     },
     "timezone": 32400,
     "id": 1851632,
     "name": "Shuzenji",
     "cod": 200
     }
```
