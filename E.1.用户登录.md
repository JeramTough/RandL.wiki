    
**简要描述：** 

- 普通用户注册接口

**请求URL：** 
- ` http://localhost:8666/randl/login/users `
  
**请求方式：**
- POST

**Params参数：** 
`无`
 
**raw json类型 参数：** 
``` 
{
  "action":"login",
  "message":{
     "uep": "1171867004@qq.com",
     "password":"9999999999"
  }
}
``` 






**json参数说明：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|uep |是  |string |可以填帐号名、邮箱、手机号码   |
|password |是  |string |密码   |

 **返回示例**

``` 
{
    "statusCode": 666,
    "message": {
        "username": "aaaaaa",
        "password": "9999999999",
        "phoneNumber": "13367686666",
        "gender": "female",
        "age": "100",
        "email": "1171867004@qq.com",
        "birthday": null,
        "qqNumber": "111123232",
        "smsVerificationCode": null,
        "emailVerificationCode": null,
        "userId": "2",
        "nickname": "user111",
        "surfaceImageUrl": "http://localhost:8080/randl/surfaceImage?name=default.jpg"
    }
}
```
数据库效果
![](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/b.png)

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|statusCode |int   |状态码  |
|message |Object   |用户信息对象  |

 **状态码说明** 
 
|状态码|说明|
| :------------: | :------------: |
| 301  |  登录信息有误或者用户不存在 |
| 666  |  登录成功 |

 **备注** 







