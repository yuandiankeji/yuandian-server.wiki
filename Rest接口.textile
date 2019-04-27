Rest接口返回消息格式全部为json格式
所有接口为  ip:port/...

1.通用返回消息格式（为所有消息的格式）
{
"code": 100,
"message": "成功",
"content": ""
}

2.code码与message
100:成功
-1001:用户名或密码错误
-1002:用户不存在
-1003:用户未登录
//待添加...

3.接口
用户信息接口 GET /user/info/{uid}
示例：/user/info/123456
消息返回：
{
"code": 100,
"message": "成功",
"content": {
"uid": 44689882039189504,
"account": "178323wefw",
"phoneNum": "18910430596",
"mail": "179979304@qq.com",
"sex": 1,
"headUrl": "/user/1234566.jpg",
"passWord": "",
"nickName": "rick",
"signature": "在这里大家真诚交流",
"qq": "179979304",
"wechat": "luyufeng_24",
"alipay": "",
"ip": "",
"registration": 1556356696000,
"hAddress": "我的地址",
"birthday": 1556356696000
}
}

注册用户接口 POST /user/resiger
上传参数：json格式  
{
"uid": 44689882039189504,
"account": "178323wefw",
"phoneNum": "18910430596",
"mail": "179979304@qq.com",
"sex": 1,
"headUrl": "/user/1234566.jpg",
"passWord": "",
"nickName": "rick",
"signature": "在这里大家真诚交流",
"qq": "179979304",
"wechat": "luyufeng_24",
"alipay": "",
"ip": "",
"registration": 1556356696000,
"hAddress": "我的地址",
"birthday": 1556356696000
}

