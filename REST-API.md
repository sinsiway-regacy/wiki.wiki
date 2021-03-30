### 설계 규칙

1. URI는 정보의 자원을 표현해야 한다.
```
resource는 동사보다는 명사를, 대문자보다는 소문자를 사용한다.
resource의 *도큐먼트 이름으로는 단수 명사를 사용해야 한다.
resource의 *컬렉션 이름으로는 복수 명사를 사용해야 한다.
resource의 *스토어 이름으로는 복수 명사를 사용해야 한다.
ex) GET /Member/1 -> GET /members/1
```
2. 자원에 대한 행위는 HTTP Method(GET, PUT, POST, DELETE 등)로 표현한다.
3. URI에 HTTP Method가 들어가면 안된다.
```
ex) GET /members/delete/1 -> DELETE /members/1
```
4. URI에 행위에 대한 동사 표현이 들어가면 안된다.(즉, CRUD 기능을 나타내는 것은 URI에 사용하지 않는다.)
```
ex) GET /members/show/1 -> GET /members/1
ex) GET /members/insert/2 -> POST /members/2
```
5. 경로 부분 중 변하는 부분은 유일한 값으로 대체한다.(즉, :id는 하나의 특정 resource를 나타내는 고유값이다.)
```
ex) student를 생성하는 route: POST /students
ex) id=12인 student를 삭제하는 route: DELETE /students/12
```
6. 슬래시 구분자(/ )는 계층 관계를 나타내는데 사용한다.
```
Ex) http://restapi.example.com/houses/apartments
```
7. URI 마지막 문자로 슬래시(/ )를 포함하지 않는다.
```
Ex) http://restapi.example.com/houses/apartments/ (X)
```
8. 불가피하게 긴 URI경로를 사용하게 된다면 하이픈을 사용해 가독성을 높인다.
9. 밑줄은 보기 어렵거나 밑줄 때문에 문자가 가려지기도 하므로 가독성을 위해 밑줄은 사용하지 않는다.
10. URI 경로에는 소문자가 적합하다.
```
RFC 3986(URI 문법 형식)은 URI 스키마와 호스트를 제외하고는 대소문자를 구별하도록 규정하기 때문
https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html
```
11. 파일확장자는 URI에 포함하지 않는다.
```
REST API에서는 메시지 바디 내용의 포맷을 나타내기 위한 파일 확장자를 URI 안에 포함시키지 않고 Accept header를 사용한다.
Ex) http://restapi.example.com/members/soccer/345/photo.jpg (X)
Ex) GET / members/soccer/345/photo HTTP/1.1 Host: restapi.example.com Accept: image/jpg (O)
```
12. 리소스 간에는 연관 관계가 있는 경우
```
/리소스명/리소스 ID/관계가 있는 다른 리소스명
Ex) GET : /users/{userid}/devices (일반적으로 소유 ‘has’의 관계를 표현할 때)
```

출처 : [[Network] REST란? REST API란? RESTful이란?](https://gmlwjd9405.github.io/2018/09/21/rest-and-restful.html)