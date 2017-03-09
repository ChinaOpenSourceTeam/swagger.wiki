# 接口文档

###登录接口
> 输入参数

| 参数名        | 参数类型         | 是否必须     |备注         |
| ------------- |----------------  | ----------- |----------- |
| username        | string          | 是       |            |
| password       |  string         | 是       |            |
  
> 返回数据

```
{  
	“code”: 1000 ， //返回码  
	“result”： {  
		“userKey”: ”xxxxxxxxxx”, //用户在UPM里面唯一序列号  
		“token”: ”xxxxxxxx”, //注册之后立即登录的token  
		“exireTime”: 11 //token过期时间  
	}  
}

```
