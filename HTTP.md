### Method
* GET : 가져오기
* PUT : 자원 전체 수정
* PATCH : 자원 일부 수정
* POST : 자원 등록
* DELETE : 자원 삭제

### Content-type
"application/json;charset=UTF-8"

### Accept
"application/json;charset=UTF-8"

### Request Body
```java
{
    id: 10,
    name: 'cuwon'
}
```

### Response Body
```java
# 성공(기본)
{
    "data" : {
        "id" : "1"
    }
}

# 성공(예외)
{
    "success" : {
        "code": 404 //사용자 지정 코드
        "message": "id not found."
    },
    "data" : {
        "id" : "1"
    }
}

# 실패
{
    "error" : {
        "code": 404 //사용자 지정 코드
        "message": "id not found."
    }
}
```