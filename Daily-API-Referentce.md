### REST API Reference

***
* Version : 0.0.1
## 메인
(_크롤링 데이터 확인 후 수정 될 수 있습니다._)
## 오늘의 승부 예측
|          Clubs                          | Descriptions |
| :-----------:                           | :-----------: |
| GET/statistics                          |    [오늘의 승부예측 리스트 조회](#오늘의 승부예측 리스트 조회) |
| POST/statistics/daily-reply             |    [오늘의 승부예측 댓글 작성](#2)    |
| POST/statistics/daily-reply-favorite    |    [오늘의 승부예측 댓글 좋아요](#3)  |
| POST/statistics/daily-reply-declaration |    [오늘의 승부예측 댓글 신고하기](#4)|
***
## #오늘의 승부예측 리스트 조회 GET statistics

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
|   `win_club`   |    Array         |    오늘의 승부예측 목록    |
|    team_name |  String  | 팀명   |
|   team_persent  |  Integer  |   승부예측 퍼센트 |
|team_count |Integer   |승부예측 카운트 |
|team_logo|String  |팀명 db 저장명|
|   `lose_club`   |    Array         |    오늘의 승부예측 목록    |
|    team_name |  String  | 팀명   |
|   team_persent  |  Integer  |   승부예측 퍼센트 |
|team_count |Integer   |승부예측 카운트 |
|team_logo|String  |팀명 db 저장명|
</div>
</details>

**성공 예제**
<details>
<summary>성공 예제 확인하기</summary>
<div markdown="1">

<pre><span class="pl-ii">GET /statistics</span>

{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상 처리 되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : [
   { 
      <span class="pl-ent">"win_club"</span> : [
        {
          <span class="pl-ent">"team_name"</span> : <span class="pl-c1">SSG</span>,
          <span class="pl-ent">"team_persent"</span> : <span class="pl-c1">20</span>,
          <span class="pl-ent">"team_count"</span> : <span class="pl-c1">2</span>,
          <span class="pl-ent">"team_logo"</span> : <span class="pl-s"><span class="pl-pds">"</span>##$###$$##<span class="pl-pds">"</span></span>
        },
        <span class="pl-ii">...</span>
      ],
     <span class="pl-ent">"lose_club"</span> : [
       {
         <span class="pl-ent">"team_name"</span> : <span class="pl-c1">두산</span>,
          <span class="pl-ent">"team_persent"</span> : <span class="pl-c1">80</span>,
          <span class="pl-ent">"team_count"</span> : <span class="pl-c1">8</span>,
          <span class="pl-ent">"team_logo"</span> : <span class="pl-s"><span class="pl-pds">"</span>$$###$$##<span class="pl-pds">"</span></span>
       },
       <span class="pl-ii">...</span>
     ]
   },
  ]
}</pre>
</div>
</details>

***

## 오늘의 승부예측 댓글 작성 
**Request Parameters**


### 오늘의 승부예측 페이지의 승부예측 댓글 작성 POST/statistics/daily-reply
| Filed | Type | Description |
| :--- | :---| :---|
| comment    |String   | 댓글 내용  |

<pre><span class="pl-ii">POST /statistics/reply</span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상적으로 처리되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : []
}</pre>

### 오늘의 승부예측 댓글 좋아요 POST/statistics/daily-reply-favorite   
**Request Parameters**

<pre><span class="pl-ii">POST /daily-reply-favorite</span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상적으로 처리되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : []
}</pre>


### 오늘의 승부예측 댓글 신고하기 POST/statistics/daily-reply-declaration 
**Request Parameters**

<pre><span class="pl-ii">POST //daily-reply-declaration </span>
{
 <span class="pl-ent">"code"</span> : <span class="pl-c1">200</span>,
 <span class="pl-ent">"message"</span> : <span class="pl-s"><span class="pl-pds">"</span>정상적으로 처리되었습니다.<span class="pl-pds">"</span></span>,
 <span class="pl-ent">"data"</span> : []
}</pre>




