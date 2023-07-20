### 📌 컬럼 및 카드 전체 조회 : GET /api/columns

#### Response

_200 OK_

``` json
[ {
  "columnId" : 1,
  "columnName" : "해야 할 일",
  "cards" : [ {
    "cardId" : 2,
    "cardTitle" : "프로젝트 계획하기",
    "cardContent" : "API 명세서 작성하기"
  }, {
    "cardId" : 1,
    "cardTitle" : "Git 공부하기",
    "cardContent" : "add, commit, push 명령어"
  } ]
}, {
  "columnId" : 2,
  "columnName" : "하고 있는 일",
  "cards" : [ {
    "cardId" : 3,
    "cardTitle" : "그라운드 룰 정하기",
    "cardContent" : "코어타임을 지키자"
  } ]
} ]
```

<br/>
<hr/>

### 📌 컬럼 생성 : POST /api/columns

#### Request Body

``` json
{
  "columnName" : "컬럼 이름"
}
```

#### Response

_200 OK_

``` json
{
  "columnId" : 1
}
```

<br/>
<hr/>

### 📌 컬럼 수정: PUT /api/columns/{id}

#### Request Body

``` json
{
  "changedColumnName" : "변경된 컬럼 이름"
}
```

#### Response

_200 OK_

<br/>
<hr/>

### 📌 컬럼 삭제 : DELETE /api/columns/{id}

#### Response

_200 OK_