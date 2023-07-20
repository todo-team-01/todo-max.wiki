### 📌 사용 기록 전체 조회 : GET /api/histories

#### Response

_200 OK_

``` json
[ {
  "historyId" : 2,
  "historyCreatedAt" : "2023-07-19T10:28:02.185389",
  "historyContent" : "테스트 제목을(를) 해야 할 일에 등록하였습니다."
}, 
{
  "historyId" : 1,
  "historyCreatedAt" : "2023-07-19T10:28:02.185365",
  "historyContent" : "Git 공부하기을(를) 해야 할 일에 등록하였습니다."
} ]
```

<br/>
<hr/>

### 📌 사용 기록 전체 삭제 : DELETE /api/histories

#### Response

_200 OK_