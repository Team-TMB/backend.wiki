### REST API Reference

***
* Version : 0.0.1
## 메인
(_크롤링 데이터 확인 후 수정 될 수 있습니다._)
## 오늘의 승부 예측
|          Clubs                          | Descriptions |
| :-----------:                           | :-----------: |
| GET/status                  |    [오늘의 승부예측 리스트 조회](#daily-kbo) |
| POST/status/daily-reply             |    [오늘의 승부예측 댓글 조회](#2)    |
| POST/status/daily-reply-writer      |    [오늘의 승부예측 댓글 작성](#2)    |
| POST/status/daily-reply-favorite    |    [오늘의 승부예측 댓글 좋아요](#3)  |
| POST/status/daily-reply-declaration |    [오늘의 승부예측 댓글 신고하기](#4)|
| POST/status/chat                    |    [채팅방 API](#4)|
| POST/status/chat/list               |    [채팅방 LIST API](#4)|
| POST/status/chat/list/game               |    [채팅방 미니투표 API ](#4)|
***
## 오늘의 승부예측 리스트 조회 GET status

**Request Parameters**

오늘의 승부예측 페이지의 승부예측 승리/패배 카운트를 조회하는 API입니다. 
| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |


**Response Parameters**

HTTP Result Code가 200 OK일 때 반환하는 정보입니다.

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|   `home_club`   |    Array         |    오늘의 승부예측 목록    |
|    team_name |  String  | 팀명   |
|team_count |Integer   |승부예측 카운트 |
|team_logo|String  |팀로고|
|   `away_club`   |    Array         |    오늘의 승부예측 목록    |
|    team_name |  String  | 팀명   |
|team_count |Integer   |승부예측 카운트 |
|team_logo|String  |팀로고|
|`status` |String  | 경기 진행 상황 |
|today|Integer|경기 날짜 |
|time|Integer|경기 시간|


</div>
</details>

**성공 예제**
<details>
<summary>성공 예제 확인하기</summary>
<div markdown="1">

<pre><span class="pl-ii">GET /status</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"home_club"</span> : [
        {
          <span class="pl-ent">"team_name"</span> : <span class="pl-c1">"SSG"</span>,
          <span class="pl-ent">"team_count"</span> : <span class="pl-c1">2</span>,
          <span class="pl-ent">"team_logo"</span> : <span class="pl-s"><span class="pl-pds">"</span>##$###$$##<span class="pl-pds">"</span></span>
        },
        <span class="pl-ii">...</span>
      ],
     <span class="pl-ent">"away_club"</span> : [
       {
         <span class="pl-ent">"team_name"</span> : <span class="pl-c1">"두산"</span>,
          <span class="pl-ent">"team_count"</span> : <span class="pl-c1">8</span>,
          <span class="pl-ent">"team_logo"</span> : <span class="pl-s"><span class="pl-pds">"</span>$$###$$##<span class="pl-pds">"</span></span>
       },
        <span class="pl-ent">"status"</span> : <span class="pl-c1">"진행중"</span>,
        <span class="pl-ent">"today"</span> : <span class="pl-c1">"23-12-23"</span>,
        <span class="pl-ent">"time"</span> : <span class="pl-c1">"14:00"</span>,
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>

***

## 오늘의 승부예측 댓글 POST status
**Request Parameters**


### 오늘의 승부예측 페이지의 승부예측 댓글 조회 Get/status/daily-reply
| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    id|  String  | 아이디   |
|    content|  String  | 댓글 내용   |
|    title_club|  String  | 댓글 작성자 팀명  |
|    like_count|  Integer| 좋아요 COUNT   |

<pre><span class="pl-ii">POST/status/daily-reply</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"id"</span> : <span class="pl-c1">"baseball001"</span>,
          <span class="pl-ent">"content"</span> : <span class="pl-c1">"크....투수 지렸다....."</span>  ,
          <span class="pl-ent">"title_club"</span> : <span class="pl-s"><span class="pl-pds""</span>"삼성"<span>,
          <span class="pl-ent">"like-count"</span> : <span class="pl-c1">263</span>
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>

### 오늘의 승부예측 페이지의 승부예측 댓글 작성 POST/status/daily-reply-writer

| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    id|  String  | 아이디   |
|    content|  String  | 댓글 내용   |

<pre><span class="pl-ii">POST/status/daily-reply-writer</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"id"</span> : <span class="pl-c1">"baseball001"</span>,
          <span class="pl-ent">"content"</span> : <span class="pl-c1">"ㅋㅋ 님들 이거보셈 ㅋㅋ" </span>  
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>


### 오늘의 승부예측 댓글 좋아요 POST/status/daily-reply-favorite   


| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    boardId |  String  |댓글 아이디   |
|    content|  String  | 댓글 내용   |
|    board_Count|  Integer| 댓글 좋아요 갯수   |

<pre><span class="pl-ii">POST/status/daily-reply-favorite</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"id"</span> : <span class="pl-c1">"baseball001"</span>,
          <span class="pl-ent">"content"</span> : <span class="pl-c1">"이거 좋아요 눌러줘" </span>, 
          <span class="pl-ent">"board_Count"</span> : <span class="pl-c1">1004</span>
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>

### 오늘의 승부예측 댓글 신고하기 POST/status/daily-reply-declaration 

| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    declaration_No |  Integer  | 댓글 신고 넘버   |
|    username|  String  | 신고 당하는 사람   |
|    name|  String  |신고하는 사람   |
|    content|  String  | 댓글 내용   |

<pre><span class="pl-ii">POST/status/daily-reply-declaration</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"declaration_No "</span> : <span class="pl-c1">382</span>,
          <span class="pl-ent">"username"</span> : <span class="pl-c1">"kingWang01" </span>,
          <span class="pl-ent">"name"</span> : <span class="pl-c1">"baseball001"</span>,
          <span class="pl-ent">"content"</span> : <span class="pl-c1"> "욕을 너무 하네요 ㄷㄷ" </span>  
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>


***

## 채팅 API POST status
**Request Parameters**

### 채팅방 API  POST/status/chat

| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |

<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    chat_id|  String  | 채팅방 id   |
|    profile|  String  | 프로필  |
|    team_color |  String  |팀명 컬러|
|    content|  String  | 채팅 내용|

<pre><span class="pl-ii">POST/status/chat</span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"chat_id"</span> : <span class="pl-c1">"ChatId"</span>,
          <span class="pl-ent">"profile"</span> : <span class="pl-c1">"####@@@###"</span>,
          <span class="pl-ent">"team_color"</span> : <span class="pl-c1">"파랑"</span>,
          <span class="pl-ent">"content"</span> : <span class="pl-c1">"안녕하세요 삼성 화이팅 ~!"</span>     
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>

### 채팅방 LIST API  POST/status/chat/list

| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |


<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    hometeam|  String  | 홈 팀명   |
|    awayteam|  String  | 어웨이팀명|


<pre><span class="pl-ii">POST/status/chat/list</span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"hometeam"</span> : <span class="pl-c1">"삼성"</span>,
          <span class="pl-ent">"awayteam"</span> : <span class="pl-c1">"두산"</span>
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>


### 채팅방 미니투표 API  POST/status/chat/list/game


| Filed | Type | Description |
| :--- | :---| :---|
| -     |-    | -  |


<details>
<summary>반환 정보 조회</summary>
<div markdown="1">

| Filed | Type | Description |
| :--- | :---| :---|
|    content|  String  | 미니투표 질문 내용   |
|    Question|  Integer| 질문권 갯수|
|    Question_light_content|  String  | 질문권 왼쪽 내용|
|    Question_light_count|  Integer| 질문권 왼쪽 count|
|    Question_left_content|  String  | 질문권 오른쪽 내용|
|    Question_left_count|  Integer| 질문권 오른쪽 count |



<pre><span class="pl-ii">POST/status/chat/list/game</span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"daily-reply"</span> : [
        {
          <span class="pl-ent">"content"</span> : <span class="pl-c1">"오늘 삼성이 3번타자가 삼진 될까? 안될까"</span>,
          <span class="pl-ent">"Question"</span> : <span class="pl-c1">2</span>,
          <span class="pl-ent">"Question_light_content"</span> : <span class="pl-c1">"된다"</span>,
          <span class="pl-ent">"Question_light_count"</span> : <span class="pl-c1">30</span>,
          <span class="pl-ent">"Question_left_content"</span> : <span class="pl-c1">"안된다"</span>,
          <span class="pl-ent">"Question_left_count"</span> : <span class="pl-c1">87</span>
        },
        <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>













