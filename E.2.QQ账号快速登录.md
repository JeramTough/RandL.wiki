**第一步** 
到qq互联官网申请应用接入https://connect.qq.com/intro/login 

**第二步** 

配置 qq_configuration_tb 表
[![](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/d.png)](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/d.png)

**第三步** 

[http://meitou.org.cn:8666/randl/openQQLoginPage](http//:meitou.org.cn:8666/randl/openQQLoginPage "http://meitou.org.cn:8666/randl/openQQLoginPage")
域名必须要注册应用的域名，比如 meitou.org.cn

打开qq用户登录界面
[![](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/c.png)](https://raw.githubusercontent.com/JeramTough/RandL/master/project/images/c.png)

** 第四步** 

登录成功后会回调到
http://meitou.org.cn:8666/randl/getUserOpenId?qqUserOpenId=2E076BC89CD2F58B365940BB3B667907

** 第五步** 

通过回调页面的url，解析出qqUserOpenId的值,再调用登录接口，账号和密码都是qqUserOpenId的值.

