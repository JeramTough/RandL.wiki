    
**简要描述：** 

- 通过邮箱地址快速注册账号

**请求URL：** 
- ` http://localhost:8666/randl/register/emailUsers `
  
**请求方式：**
- POST

**Params参数：** 
`无`
 
**raw json类型 参数：** 
``` 
{
  "action":"register",
  "message":{
	"password":"73979901995",
	"email":"1171867003@qq.com",
	"emailVerificationCode"
  
}

``` 






**json参数说明：** 

|参数名|必选|类型|说明|
|:----    |:---|:----- |-----   |
|action |是  |string |必须填写register   |
|password |是  |string |密码   |
|email |是  |string |电子邮箱   |
|emailVerificationCode |是  |string |邮箱验证码   |


 **返回示例**

``` 
{
    "statusCode": 666,
    "message": "用户5注册成功"
}
```
数据库效果
![](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/b.png)

 **返回参数说明** 

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|statusCode |int   |状态码  |
|message |String   |响应结果信息  |

 **状态码说明** 
 
|状态码|说明|
| :------------: | :------------: |
| 201  |  注册密码不能为空 |
| 202  |  性别只能为null，或者male，再或者female |
| 203  |  生日格式只能为 YYYY:MM:DD |
| 204  |  年龄只能是数字 |
| 205  |  邮箱格式不正确 |
| 206  |  手机号码格式异常 |
| 207  |  QQ号码格式异常 |
| 208  |  需要填写短信验证码 |
| 209  |  验证码以失效，用户请重新发送短信验证码到手机上 |
| 210  |  短信验证码填写不正确 |
| 211  |  用户名已被注册 |
| 212  |  手机号码已被注册 |
| 213  |  邮箱地址已被注册 |
| 214  |  邮箱验证码以失效，用户请重新发送验证码到邮箱上 |
| 215  |  需要填写邮箱验证码 |
| 216  |  邮箱验证码填写不正确 |
| 217  |  手机号码并未填写 |
| 218  |  邮箱地址并未填写 |
| 219  |  注册的电话号码与验证的号码不是同一个 |
| 220  |  注册的邮箱地址与验证的邮箱不是同一个 |
| 221  |  用户名未填写 |
| 666  |  注册成功 |

 **备注** 







