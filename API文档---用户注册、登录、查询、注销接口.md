# 创建接口（用户注册）  

路径：`/api/users`  
方法：POST  
内容：
```json
{
  "username": "abcabc",
  "name": "fkkyou",
  "password": "fsfsf"
}
```
返回示例：  
```json
{
  "username": "abcabc",  
  "name": "fkkyou",  
  "id": "safj;asfj"
}
```

用户利用这个接口进行注册。其中，username一项被保证唯一性。

# 登录接口

路径：`/api/login`  
方法：POST  
内容：  
```json
{
  "username": "abcabc",
  "password": "fsfsf"
}
返回值：
```json
{
  "token": "fff",
  "username": "abcabc",
  "name": "abcabc"
}
```

***

以下接口需要在Authorization头中提供Token，示例：`Authorization: Bearer sadfjkknvadfughaofnafnoiaisfiouf`

# 查询接口

路径：`/api/users`  
方法：GET  
返回一个数组，包含所有注册用户的信息（id、username和name）  

路径：`/api/users/用户名`  
方法：GET  
返回一个数组，包含该用户的信息（id、username和name）  

# 删除接口

路径：`/api/users`  
方法：DELETE  
内容：  
```json
{
  "password": "asfdasdf"
}
```
返回值：204为成功，404为不存在该用户。  
删除一个用户，用于用户注销操作。系统会从 token 中解析出用户名，再较验其密码 Hash 是否与 DELETE 包内容中的 password 一致，若一致，则进行删除操作。