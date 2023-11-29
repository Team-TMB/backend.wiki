# REST API Reference
- Version : 0.0.1

## 메인
### 월간 승리요정 😇
| Members             | Descriptions                                     |
|---------------------|--------------------------------------------------|
| **GET** /statistics | [월간 승리요정 리스트 조회](#월간 승리요정 리스트 조회-get-statistics) |
***
### 월간 승리요정 리스트 조회 GET statistics

**Request Parameters**

월간 승리요정 페이지의 승리요정 1~5등 / 패배요정 1~5등 조회하는 API입니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

| Filed           | Type    | Description |
|-----------------|---------|-------------|
| `win_members`     | Array   | 승리요정 목록     |
| rank            | Integer | 등 수         |
| win_fairy_count |Integer|승리요정 횟수|
| vote_percent    |Integer|적중률|
| nickname        | String  | 닉네임         |
| title           |String|한마디|
| `lose_members`  |Array|패배요정 목록|
| rank            |Integer|등 수|
| lose_fairy_count |Integer|패배요정 횟수|
| vote_percent    |Integer|적중률|
| nickname        |String|닉네임|
| title           |String|한마디|

**성공 예제**

```json
GET /statistics

{
 "code" : 200,
 "message" : "정상적으로 처리되었습니다.",
 "data" : [
   { 
      "win_members" : [
        {
          "rank" : 1,
          "win_fairy_count" : 10,
          "vote_percent" : 75,
          "nickname" : "테스트유저",
          "title" : "야호~"
        },
        ...
      ],
     "lose_members" : [
       {
         "rank" : 1,
         "lost_fairy_count" : 4,
         "vote_percent" : 100,
         "nickname" : "직관가면맨날짐",
         "title" : "ㅜㅜ"
       },
       ...
     ]
   },
  ]
}
```