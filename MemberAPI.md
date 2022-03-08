로그인, 로그아웃에 대한 상세 스펙 설명서입니다.
<br>
## 회원 로그인 기능
<code>POST</code>요청을 보내며, 회원 등록이 되어있는지 확인 후, 이전 발급한 토큰의 기간 확인.  
기간 안지났으면 토큰 전송, 기간 지났으면 재발급 후 토큰 전송, 발급한 토큰 없으면 발급 후 토큰 전송.

**URL**
```text
POST /member/login
http://localhost:8080/
```
**Request**
```JSON
{
  "id": "admin",
  "password": "1234"
}
```
**Response**
```JSON
{
  "accessToken": "token value"
}
```
성공시 200 Status Code(OK)를 출력.
로그인 실패시 exception 처리에 맞게 Status Code를 출력.  
<br>
## 회원 로그아웃 기능
<code>GET</code>요청을 보낸다.
**URL**
```text
GET /member/logout
http://localhost:8080/
```
성공시 200 Status Code(OK)를 출력.