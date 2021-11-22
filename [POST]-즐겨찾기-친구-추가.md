|  <center>메소드</center> |  <center>경로</center> |  <center> 설명 </center> |
|:--------:|:--------:|:--------:|
| <center>**POST**</center> | <center>/friends</center> | <center>글 작성</center> |



### Request Header
``` json
{
        "x-auth-token": "eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp"
}
```

### Request body
``` json
{
     "name" : "hide on bush"
}
```

### Respond Body #1 보관함으로 가는 경우 / status : 201
``` json

{
    "success": true,
    "data": {
        "friends": [
            {
                "_id": "61925c37df29382902a1f7d2",
                "user_id": [
                    "61925b78df29382902a1f7bf",
                    "6193c777a431796bfc070800"
                ],
                "name": "갓양갱",
                "tier": "PLATINUM",
                "win": 37,
                "lose": 60,
                "profileIconId": 4,
                "puuid": "i5gKTLvIA-uzreFN3aIsmEczktXZMRFUAQeyhTLTYqQl5Ygh2e5YenX8msliqkmpavsQjwura-IQcw",
                "lol_id": "F5dwK0G06KJyIkJGV3nUc0_t8NVcIQPcB2-Hk_ZfzoRsww",
                "rank": "III"
                "leaguePoint": "23", 
            },
            {
                "_id": "6193cc4da431796bfc07085e",
                "user_id": [
                    "6193c777a431796bfc070800"
                ],
                "name": "남탓금지게임하기",
                "tier": "tier",
                "win": 0,
                "lose": 0,
                "profileIconId": 907,
                "puuid": "aN7F95MO-AESfQzYLg2HZt81Ic_EBEqbPTki6yOVVOp_Q07VX2UPg88rh6Qef-RoL222sqHDp1Q0uA",
                "lol_id": "Bgu_qE73huDB0DTnCVj6U5T1YJN59rVBFenPlREuh4vK-1ruc8VukDnZ7w"
            }
        ]
    }
}
```


### Fail #1 내부 서버 오류 / status : 500
``` json
{

    "success": false,
    "message": "서버 오류"
}
```