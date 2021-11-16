|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**PATCH**</center> | <center>/users</center> | <center>회원정보 수정</center> |



### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Body
``` json
{
    "ispush" : false
}
```

### Respond Body
``` json
{
    "success": true,
    "data": {
        "user": {
            "ispush": false
        }
    }
}
```

### Fail #1 내부 서버 오류 / status : 500
``` json
{
	"success": false,
	//실패 원인 메세지
	"msg": "서버 오류"
}
```

### Fail #2 잘못된 요청 / status : 400
``` json
{
	"success": false,
	//실패 원인 메세지
        "msg": "조건에 맞지 않는 요청"
}
```