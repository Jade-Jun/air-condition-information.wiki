# 전체 정보 API
# 개요
```
이 문서는 파일로 저장된 대기정보 중 해당 지역(서울, 대구, 부산...)의 하위 지역구 (중구, 남구)에 대한 정보를 가져오는 API이다
```

# 정보
* url : [domain]/api/getCityData/`:sidoName`/`:city`
* type : get

# param
`sidoName` (String) 지역 이름
`city` (String) 지역구 이름

# Response
~~~
{
    data: [
        {
            cityName: "강동구",
            dataTime: "2018-04-23T06:00:00.000Z",
            so2Value: "0.003",
            coValue: "0.3",
            o3Value: "0.044",
            no2Value: "0.011",
            pm10Value: "5",
            pm25Value: "2"
        }
    ]
}
~~~

## 상세설명
- `cityName` (String) 이벤트 url (해당 url이 존재할 경우 회원가입 완료후 
해당 주소로 이동함)
- `dataTime` (date) 측정 시간 (오염도 측정 연-월-일 시간-분)
- `so2Value` (string) 아황산가스 농도 (ppm)
- `coValue₩` (string) 일산화탄소 농도 (ppm)
- `o3Value`  (string) 오존 농도 (ppm)
- `no2Value` (string) 이산화질소 농도 (ppm)
- `pm10Value` (string) 미세먼지 (PM10) 24시간 예측 이동 농도 (㎍/㎥)
- `pm25Value` (string) 메세먼지 (PM2.5) 농도 (㎍/㎥)
