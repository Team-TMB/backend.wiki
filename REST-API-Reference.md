# REST API Reference
- Version : 0.0.1

## 메인
### 월간 승리요정 😇
| Members             | Descriptions                                     |
|---------------------|--------------------------------------------------|
| **GET** /statistics | [월간 승리요정 리스트 조회](#월간-승리요정-리스트-조회-get-statistics) |
|**POST** /statistics/reply|[월간 승리요정 댓글 작성](#월간-승리요정-댓글-작성-post-statisticsreply) |
|**POST** /statistics/reply-favorite|[월간 승리요정 댓글 좋아요](#월간-승리요정-댓글-좋아요-post-statisticsreply-favorite)|
|**GET** /profile|[월간 승리요정 프로필 조회](#월간-승리요정-프로필-조회-get-profile)|
|**GET** /statistics/week|[지난 승부예측 조회](#지난-승부예측-조회-get-statisticsweek)|
***
### 월간 승리요정 리스트 조회 GET statistics

**Request Parameters**

월간 승리요정 페이지의 승리요정/패배요정 리스트를 조회하는 API입니다.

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
| member_id |Integer|사용자 ID|
| nickname        | String  | 닉네임         |
| title           |String|한마디|
| `lose_members`  |Array|패배요정 목록|
| rank            |Integer|등 수|
| lose_fairy_count |Integer|패배요정 횟수|
| vote_percent    |Integer|적중률|
| member_id |Integer|사용자 ID|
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
          "member_id" : 13,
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
         "member_id" : 25,
         "nickname" : "직관가면맨날짐",
         "title" : "ㅜㅜ"
       },
       ...
     ]
   },
  ]
}
```

### 월간 승리요정 댓글 작성 POST statistics/reply

**Request Parameters**

월간 승리요정 페이지의 댓글을 작성하는 API입니다.

|Filed|Type|Description|
|-|-|-|
|comment|String|댓글 내용|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

| Filed           | Type    | Description |
|-----------------|---------|-------------|
|-|-|-|

**성공 예제**

```json
POST /statistics/reply

{
 "code" : 200,
 "message" : "정상적으로 처리되었습니다.",
 "data" : []
}
```

### 월간 승리요정 댓글 좋아요 POST statistics/reply-favorite

**Request Parameters**

월간 승리요정 페이지의 댓글에 좋아요 기능 API입니다.

|Filed|Type|Description|
|-|-|-|
|commentId|Long|댓글 ID|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

| Filed           | Type    | Description |
|-----------------|---------|-------------|
|-|-|-|

**성공 예제**

```json
POST /statistics/reply-favorite/1

{
 "code" : 200,
 "message" : "정상적으로 처리되었습니다.",
 "data" : []
}
```
### 월간 승리요정 프로필 조회 GET /profile

**Request Parameters**

월간 승리요정 페이지의 프로필 조회 API입니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

| Filed           | Type    | Description |
|-----------------|---------|-------------|
|nickname|String|닉네임|
|profile_image_url|String|프로필 이미지 url|
|win_fairy_count|Integer|승리요정 횟수|
|lose_fairy_count|Integer|패배요정 횟수|

**성공 예제**

```json
GET /profile/1

{
 "code" : 200,
 "message" : "정상적으로 처리되었습니다.",
 "data" : [
   {
     "nickname" : "내이름은 남도일",
     "profile_image_url" : "/profile/asd123sdasd.jpg",
     "win_fairy_count" : 8,
     "lose_fairy_count" : 1
   }
 ]
}
```

### 지난 승부예측 조회 GET statistics/week

**Request Parameters**

지난 승부예측 리스트를 조회하는 API입니다.

|Filed|Type|Description|
|-|-|-|
|-|-|-|

**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

| Filed           | Type    | Description |
|-----------------|---------|-------------|
|`games`|Array|경기 리스트|
|match_date|String|경기날짜|
|`matches`|Array|경기날짜|
|home_team|String|홈 팀명|
|home_score|Integer|홈 팀 스코어|
|home_vote_per|String|홈 팀 투표율|
|away_team|String|어웨이 팀명|
|away_score|Integer|어웨이 팀 스코어|
|away_vote_per|String|어웨이 팀 투표율|

**성공 예제**

```json
GET /statistics/week/1

{
 "code" : 200,
 "message" : "정상적으로 처리되었습니다.",
 "data" : {
   games : [
     {
       match_date : "2023.10.1",
       matches : [
         {
           "home_team" : "기아 타이거즈",
           "home_score" : 7,
           "home_vote_per" : "65%",
           "away_team" : "두산 베어스",
           "away_score" : 5,
           "away_vote_per" : "35%"
         },
         ...
       ]
     },
     ...
   ]
 }
}
```