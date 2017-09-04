    
**简要描述：** 

- 用户通过手机或者邮箱重置密码

**请求URL：** 
- ` http://localhost:8666/randl/reset/password `
  
**请求方式：**
- POST

**Params参数：** 
`无`
 
**raw json类型 参数：** 
``` 
{
	"action":"reset password",
	"message":{
	"newPassword":"9999999999",
	"smsVerificationCode":"7346",
	"emailVerificationCode":"460556"
	}
}

``` 






**json参数说明：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|action |是  |string |必须填写reset password   |
|newPassword |是  |string |	重置的新密码   |
|smsVerificationCode |看情况  |string |通过手机重置时，需要短信验证码   |
|emailVerificationCode |看情况  |string |通过邮箱重置时，需要邮箱验证码   |


 **返回示例**

``` 
{
    "statusCode": 230,
    "message": "未发送过短信验证码或者邮箱验证码"
}
```


 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|statusCode |int   |状态码  |
|message |String   |响应结果信息  |

 **状态码说明** 
 
|状态码|说明|
| :------------: | :------------: |
| 208  |  需要填写短信验证码 |
| 209  |  验证码以失效，用户请重新发送短信验证码到手机上 |
| 210  |  短信验证码填写不正确 |
| 214  |  邮箱验证码以失效，用户请重新发送验证码到邮箱上 |
| 215  |  需要填写邮箱验证码 |
| 216  |  邮箱验证码填写不正确 |
|501	|	改手机号码未注册过|
|502	|	改邮箱地址未注册过|
|503	|	新密码未填写|
|504	|	未发送过短信验证码或者邮箱验证码|
| 666   |  重置密码成功 |

 **备注** 







