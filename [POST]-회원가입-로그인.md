|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/users</center> | <center>회원가입/로그인</center> |




### Request body
``` json
{
	//user 식별을 위한 디바이스 ID
	"device_id":"abc123",
        "firebaseToken" : "dfjdkfjdf"


       
}
```

### Respond Body #1 앱 첫 접속 시 status : 201
``` json
{
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImlkIjoiNjBlZDEwZWRhOTlkZjczNGQwZjQxOTA3In0sImlhdCI6MTYyNjE0OTk3MCwiZXhwIjoxNjI2NTA5OTcwfQ.EJ6qQYNcK8pJQOau0-Zr280ReBcd7eNp2eAvddfZ5XU"
    }
}
```

### Respond Body #2 앱 접속 이력 있을 시 status : 200
``` json
{
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7ImlkIjoiNjBlZDEwZWRhOTlkZjczNGQwZjQxOTA3In0sImlhdCI6MTYyNjE0OTk3MCwiZXhwIjoxNjI2NTA5OTcwfQ.EJ6qQYNcK8pJQOau0-Zr280ReBcd7eNp2eAvddfZ5XU"
    }
}
```