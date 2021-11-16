|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**DELETE**</center> | <center>/friends?_id</center> | <center>친구 삭제</center> |



### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request Query
-  _id : 삭제하고자 하는 friend id

### URL 쿼리문
### /friends?_id=abcdfdf


### Response Body / status : 204 (삭제 후 남은 뷰)
``` json
{
    "success": true,
    "data": {
        "friends": [
            {
                "_id": "6193d29178074ff9efce591d",
                "user_id": [
                    "6193ce09db6e625aa9bea1a8"
                ],
                "name": "갓양갱",
                "tier": "PLATINUM",
                "win": 37,
                "lose": 60,
                "profileIconId": 4,
                "puuid": "i5gKTLvIA-uzreFN3aIsmEczktXZMRFUAQeyhTLTYqQl5Ygh2e5YenX8msliqkmpavsQjwura-IQcw",
                "lol_id": "F5dwK0G06KJyIkJGV3nUc0_t8NVcIQPcB2-Hk_ZfzoRsww",
                "__v": 0,
                "rank": "III"
            }
        ]
    }
}
```

### Fail #1 내부 서버 오류
``` json
{
    //실패 status (저장 실패)
    "status" : 500
    "success": false,
    "message": "서버 오류"
}
```