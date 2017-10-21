    
**简要描述：** 

- 修改用户的帐号名，密码等信息 

**请求URL：** 
- ` http://localhost:8080/randl/user/setProperties`
  
**请求方式：**
- POST

**Params参数：** 
`无`
 
**raw json类型 参数：** 
``` 
{
	"action":"change properties",
	"message":{
	"userId":"3",
	"password":"66666666666",
	"phoneNumber":null,
	"gender":"male",
	"username":null,
	"age":"21",
	"email":null,
	"birthday":"2003-02-21",
	"qqNumber":"777777777",
	"nickname":"abcdrddd",
	"surfaceImageUrl":"http://lalallala.jpg",
	"smsVerificationCode":"9076",
	"emailVerificationCode":"626748"
	}
}

``` 






**json参数说明：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|action |是  |string |必须填写change properties   |
|userId |是  |string |用户Id   |
|username |否  |string |帐号名   |
|password |否  |string |密码   |
|phoneNumber |否  |string |手机号码   |
|gender |否  |string |性别 (male/female)   |
|age |否  |string |年龄   |
|email |否  |string |电子邮箱   |
|birthday |否  |string |生日（yyyy-mm-dd）   |
|qqNumber |否  |string |qq号码   |
|nickname |否  |string |昵称   |
|surfaceImageUrl |否  |string |头像图片url   |
|smsVerificationCode |看情况  |string |短信验证码   |
|emailVerificationCode |看情况  |string |邮箱验证码   |


 **返回示例**

``` 
{
    "statusCode": 666,
    "message": "修改成功"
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
| 666  |  注册成功 |
|401 	|	userId 未填写或者不存在|
|402	|	即将修改的手机号码与当前用户注册的手机号码相同|
|403	|	发送验证码的手机号码不是当前用户注册的手机号码|
|404	|	即将修改的邮箱地址与当前用户注册的邮箱地址相同|
|405	|	发送验证码的邮箱地址不是当前用户注册的邮箱地址|

 **备注** 
1.  当需要修改绑定的手机号码和邮箱地址，需要填写验证码







