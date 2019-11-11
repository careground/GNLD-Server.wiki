

## 센서데이터 저장하기

| 메소드 | 경로     | 짧은 설명                                               |
| ------ | -------- | ------------------------------------------------------- |
| POST    | /sensor | 사용자의 화분 센서에 측정된 데이터 저장 |

### 요청 헤더

```
authorization : token
```

### 요청 바디

```json
{
    "soil_water" : "화분 토양 수분",
    "temperature" : "주변 온도",
    "humidity" : "주변 습도",
    "fine_dust" : "주변 미세먼지 농도(PM10로 저장해주세요)",
    "co_gas" : "주변 일산화탄소 농도"
}
```

### 요청 바디 예시

```json
{
    "soil_water" : "34",
    "temperature" : "20.3",
    "humidity" : "45.6",
    "fine_dust" : "12",
    "co_gas" : "2.5"
}
```

### 응답 바디

#### 생성 성공

```json
{
    "message": "success"
}
```

#### 생성 실패

```json
{
    "message": "fail"
}
```

#### token 없을 때

```json
{
    message: "access denied"
}
```


## 최근 sensor데이터 가져오기

| 메소드 | 경로     | 짧은 설명                                               |
| ------ | -------- | ------------------------------------------------------- |
| GET    | /sensor | 센서 데이터 최근 1개 가져오기 |

### 요청 헤더

```
authorization : token
```

#### 조회 성공 응답 바디

#### 데이터 성공 설명 [true는 정상, false는 위험]

```json
{
    "message": "success",
    "soil_water": true(또는 false),
    "temperature": true(또는 false),
    "fine_dust": true(또는 false),
    "co_gas": true(또는 false)
}
```


#### 데이터 가져오기 성공

```json
{
    "message": "success",
    "soil_water": true,
    "temperature": true,
    "fine_dust": true,
    "co_gas": false
}
```

#### 해당 데이터가 존재하지 않을 때

```json
{
    "message": "get data fail"
}
```





