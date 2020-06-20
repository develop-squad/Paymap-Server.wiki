# Pay-Map back-end API document

## Geocoding via Naver

**```http://devx.kr:9991/geocode```**

GET 형식으로 request를 보내주세요

**Example**
```http://devx.kr:9991/geocode?address=성신로%2099&coordinate=127.1054328,37.3595963```

### Request

|Field|Type|Essential|Description|
|---|---|---|---|
|id|String|No|네이버 API 요청 아이디|
|key|String|No|네이버 API 요청 키|
|address|String|Yes|주소 (ex.서울시 군자동 능동로 209)|
|coordinate|String|Yes|결과가 복수일 시 거리에 따라 우선순위를 부여하기 위한 좌표|

### Response
```JSON Object``` 

**Example**
```
{
  "status": "OK",
  "meta": {
    "totalCount": 1,
    "page": 1,
    "count": 1
  },
  "addresses": [
    {
      "roadAddress": "경기도 고양시 덕양구 성신로 99 햇빛마을19단지아파트",
      "jibunAddress": "경기도 고양시 덕양구 행신동 903 햇빛마을19단지아파트",
      "englishAddress": "99, Seongsin-ro, Deogyang-gu, Goyang-si, Gyeonggi-do, Republic of Korea",
      "addressElements": [
        {
          "types": [
            "SIDO"
          ],
          "longName": "경기도",
          "shortName": "경기도",
          "code": ""
        },
        {
          "types": [
            "SIGUGUN"
          ],
          "longName": "고양시 덕양구",
          "shortName": "고양시 덕양구",
          "code": ""
        },
        {
          "types": [
            "DONGMYUN"
          ],
          "longName": "행신동",
          "shortName": "행신동",
          "code": ""
        },
        {
          "types": [
            "RI"
          ],
          "longName": "",
          "shortName": "",
          "code": ""
        },
        {
          "types": [
            "ROAD_NAME"
          ],
          "longName": "성신로",
          "shortName": "성신로",
          "code": ""
        },
        {
          "types": [
            "BUILDING_NUMBER"
          ],
          "longName": "99",
          "shortName": "99",
          "code": ""
        },
        {
          "types": [
            "BUILDING_NAME"
          ],
          "longName": "햇빛마을19단지아파트",
          "shortName": "햇빛마을19단지아파트",
          "code": ""
        },
        {
          "types": [
            "LAND_NUMBER"
          ],
          "longName": "903",
          "shortName": "903",
          "code": ""
        },
        {
          "types": [
            "POSTAL_CODE"
          ],
          "longName": "10483",
          "shortName": "10483",
          "code": ""
        }
      ],
      "x": "126.8401797",
      "y": "37.6280612",
      "distance": 37905.64
    }
  ],
  "errorMessage": ""
}
```

## ZeroPay Shop Search

**```http://devx.kr:9991/zeropay```**

GET 형식으로 request를 보내주세요

**Example**
```http://devx.kr:9991/zeropay?sido=1&sigungu=7&address=중앙로```

### Request

|Field|Type|Essential|Description|
|---|---|---|---|
|sido|Number|Yes|요청 검증을 위한 키|
|sigungu|Number|Yes|요청 검증을 위한 키|
|address|String|-|주소 (ex.능동로)|
|name|String|-|상호명 (ex.낙지)|
|type|String|-|업종명 (ex.한식)|
|max|Number|No|결과가 많을 경우 받을 한도 (ex.100) (최대값 1000)|

**주소로 검색하고자 하는 경우**
```address``` 필수

**상호명으로 검색하고자 하는 경우**
```name``` 필수

**업종으로 검색하고자 하는 경우**
```type``` 필수

### Response

```JSON Array``` 
**Example**
```
[
  { 
    "shop_index":31087,
    "shop_name":"낙지에보쌈한점",
    "shop_sido":1,
    "shop_sigungu":2,
    "shop_address":"양재대로116길 8 (길동) 2층",
    "shop_type":"한식"
  },
  {
    "shop_index":31093,
    "shop_name":"낙지이야기",
    "shop_sido":1,
    "shop_sigungu":2,
    "shop_address":"상일로5길 8-11 1층",
    "shop_type":"한식"
  }
]
```
