### 📌 카드 생성 : POST /api/cards

#### Request Body

``` json
{
  "columnId" : 1,
  "cardTitle" : "카드 제목",
  "cardContent" : "카드 내용"
}
```

#### Response

_201 Created_

``` json
{
  "cardId" : 1
}
```

<br/>
<hr/>

### 📌 카드 수정: PUT /api/cards/{id}

#### Request Body

``` json
{
  "changedCardTitle" : "수정한 제목",
  "changedCardContent" : "수정한 내용"
}
```

#### Response

_200 OK_

<br/>
<hr/>

### 📌 카드 이동: PATCH /api/cards/{id}

#### Request Body

``` json
{
  "changedColumnId" : 1,
  "topCardId" : 3,
  "bottomCardId" : 2
}
```

#### Response

_200 OK_

<br/>
<hr/>

### 📌 카드 삭제 : DELETE /api/cards/{id}

#### Response

_200 OK_