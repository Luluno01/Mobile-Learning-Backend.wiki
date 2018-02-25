# 后端用户系统API说明与功能概述
## 主要功能
* [注册](#注册)
* [登录](#登录)
* [注销](#注销)
* [重置密码](#重置密码)
* [登录状态检查（非面向用户）](#登录状态检查)
* [收藏夹](#收藏夹)
* [错题本](#错题本)

## 功能-API URL对应表

| 功能（API名称） | API URL | GET | POST |
| -------- | -------- | -------- | -------- |
| [注册](#注册) | /user/register/ | 获取`staticSalt` | 提交用户名密码 |
| [登录](#登录) | /user/login/ | 获取`csrf token` (plain text) | 发送登录信息 |
| [注销](#注销) | /user/logout/ | 无 | 注销 |
| [重置密码](#重置密码) | /user/reset/ | 无 | 验证当前密码，提交新密码 |
| [登录状态检查](#登录状态检查) | /user/state/ | 登录为1，反之为0 | 无 |
| [收藏夹](#收藏夹) | /user/favorite/\* | [详见收藏夹API说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E6%94%B6%E8%97%8F%E5%A4%B9API%E8%AF%B4%E6%98%8E) | [详见收藏夹API说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E6%94%B6%E8%97%8F%E5%A4%B9API%E8%AF%B4%E6%98%8E) |
| [错题本](#错题本) | /user/flawbook/\* | [详见错题本API说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E9%94%99%E9%A2%98%E6%9C%ACAPI%E8%AF%B4%E6%98%8E) | [详见错题本API说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E9%94%99%E9%A2%98%E6%9C%ACAPI%E8%AF%B4%E6%98%8E) |

## 功能使用

### 注意事项

1. 请使用https。
2. 所有需要发送`data`的POST请求，`data`必须为以下格式的字符串：`csrfmiddlewaretoken=<getCookie('csrftoken')>&json=<json string>`,并且请求头中必须包含含有csrftoken的cookie，若为无此cookie，可向`/user/login/`发送GET请求获取。所有POST请求必须包含csrftoken cookie和data，否则将得到`403`错误。
3. 以下称以上`data`字符串中的`json=`后的部分为`data.json`，并视其为json对象。
4. 以下各个部分中，称对应功能的API地址为API URL。
5. 不按要求发送的请求，都可能得到`40x`错误或`5xx`错误。
6. 在未登录的情况下进行任何逻辑上需要登录才能成功进行的操作都将得到`401`错误。

### 注册

注册分为两个阶段：

1. 从服务器获取`staticSalt`。
2. 向服务器发送用户名和密码。

**第一阶段：**

从服务器获取`staticSalt`。
向API URL发送GET请求，服务器将在`response.responseText`中返回一个随机生成的`staticSalt`值。

**第二阶段：**

现在你有了生成密码所需的`staticSalt`，你需要按以下公式计算出密码：
```
saltedPassword = sha512(plainTextPassword, staticSalt)
```
*注意，生成的`saltedPassword`非常重要，对于单个站点，泄露`saltedPassword`与直接泄露用户明文密码无异。*

`saltedPassword`即为即将告知服务器的密码。现在你可以向服务器发送注册账户的POST请求了，请求中的`data.json`必须为以下格式：
```
{
  username: <string: username>,
  password: <string: salted password>
}
```

e.g.
```
ajax({
  type: 'POST',
  url: 'https://example.com/user/register/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken') + '&json=' + JSON.stringify({
    username: 'Admin',
    password: saltedPassword
  }),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```
至此注册流程完成。注册成功后将保持登录状态，默认记住登录状态一个月。

**Error Codes:**
1. 用户名已存在将得到一个`409`错误。
2. 跨阶段发送请求将得到一个`400`错误。

| 状态码 | 导致此状态的原因 |
| -------- | -------- |
| 400 | 跨阶段 |
| 409 | 用户名已存在 |

### 登录

登录分为两个阶段：

1. 向服务器查询用户设置密码时生成的`staticSalt`和随机生成的`dynamicSalt`。
2. 利用服务器返回的`staticSalt`和`dynamicSalt`，使用公式计算出密码。

**第一阶段：**

向服务器查询用户设置密码时生成的`staticSalt`和随机生成的`dynamicSalt`。
向API URL发送POST请求，`data.json`必须为以下格式
```
{
  username: <string: username>
}
```

e.g.
```
ajax({
  type: 'POST',
  url: 'https://example.com/user/login/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken') + '&json=' + JSON.stringify({
    username: 'Admin'
  }),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```
服务器收到请求后，会查询用户的密码对应的`staticSalt`，并随机生成一个`dynamicSalt`，以字符串形式返回一个json对象于`response.responseText`中，该json对象具有以下格式：
```
{
  staticSalt: <string: staticSalt>,
  dynamicSalt: <string: dynamicSalt>
}
```

**第二阶段：**

现在客户端已经有了登录所需的`staticSalt`和`dynamicSalt`，在本阶段，你需要利用服务器返回的`staticSalt`和`dynamicSalt`，使用以下公式计算出密码：
```
dynamicSaltedSaltedPassword = sha512(saltedPassword, dynamicSalt)
```
其中，
```
saltedPassword = sha512(plainTextPassword, staticSalt)
```
因此，
```
dynamicSaltedSaltedPassword = sha512(sha512(plainTextPassword, staticSalt), dynamicSalt)
```
`dynamicSaltedSaltedPassword`即为登录所需的加了两次盐的密码。
现在你可以向服务器发送最后的登录请求了（POST请求），`data.json`必须为以下格式
```
{
  username: <string: username>,
  password: <string: dynamicSaltedSaltedPassword>,
  remember: <boolean: remember or not>
}
```
其中，`username`为用户名，`password`即为计算出的`dynamicSaltedSaltedPassword`，`remember`为是否记住登录状态（为true则记住登录状态一个月，为false则关闭浏览器后登录失效）。

e.g.
```
ajax({
  type: 'POST',
  url: 'https://example.com/user/login/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken') + '&json=' + JSON.stringify({
    username: 'Admin',
    password: dynamicSaltedSaltedPassword,
    remember: true
  }),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 没有进行第一阶段就直接进行第二阶段（鬼知道你怎么搞到salt的）将得到`400`错误。
2. 当然会话过期也会导致`400`错误。
3. 尝试重复登录会得到`409`错误。
2. 在第二阶段，如果用户名或密码错误，将得到`400`错误。

| 状态码 | 导致此状态的原因 |
| -------- | -------- |
| 400 | 跳过第一阶段直接进行第二阶段/会话过期/用户名或密码错误 |
| 409 | 重复登录 |

### 注销

直接向API URL发送POST请求。

e.g.
```
ajax({
  type: 'POST',
  url: 'https://example.com/user/logout/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken'),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 没有登录就尝试注销将得到`401`错误

| 状态码 | 导致此状态的原因 |
| -------- | -------- |
| 401 | 尚未登录 |

### 重置密码

重置密码分为两个大阶段：

1. 验证密码。
2. 服务器接受用户设置的新密码。

**第一阶段**

本阶段实为两个小阶段合为一个阶段，这两个小阶段与[登录](#登录)的两个阶段基本一致，但`data.json`中不需要`remember`值。
在第二个小阶段完成后（用户验证当前密码通过），服务器将以字符串形式返回一个json对象于`response.responseText`中，该json对象具有以下格式：
```
{
  userId: <number: user id>,
  newStaticSalt: <string: new static salt for new password>
}
```
其中，`userId`为当前试图重置密码的用户id，`newStaticSalt`为下一阶段中生成新密码需要的盐。

**第二阶段**

现在客户端拥有生成新密码所需的`newStaticSalt`与校验所需的`userId`。在本阶段，你需要使用`newStaticSalt`按以下公式计算出你的新密码：
```
saltedPassword = sha512(plainTextPassword, newStaticSalt)
```

*注意，生成的`saltedPassword`非常重要，对于单个站点，泄露`saltedPassword`与直接泄露用户明文密码无异。*

然后向API URL发送POST请求，`data.json`必须为以下格式：
```
{
  userId: <number: user id>,
  newPassword: <string: new saltedPassword>
}
```

e.g.
```
ajax({
  type: 'POST',
  url: 'https://example.com/user/reset/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken') + '&json=' + JSON.stringify({
    userId: 1,
    newPassword: saltedPassword
  }),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

这样便能重置密码，重置密码后将需要重新登录。

**Error Codes:**

1. 奇怪的行为将会被退出登录并得到`400`错误。
2. 非常奇怪的行为也会被退出登录并得到`409`错误。
3. 会话过期会导致`400`或`409`错误

| 状态码 | 导致此状态的原因 |
| -------- | -------- |
| 400 | 跨阶段发送POST请求/会话过期/用户名或密码错误/用户id错误 |
| 409 | 没有验证密码即尝试设置新密码 |

### 登录状态检查

向API URL发送GET请求。`response.responseText`为`1`则为已登录，为`0`则为未登录。

e.g.
```
ajax({
  type: 'GET',
  url: 'https://example.com/user/state/',
  data: 'csrfmiddlewaretoken=' + getCookie('csrftoken'),
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

### 收藏夹

[详见收藏夹API说明。](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E6%94%B6%E8%97%8F%E5%A4%B9API%E8%AF%B4%E6%98%8E)

### 错题本

[详见错题本API说明。](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E9%94%99%E9%A2%98%E6%9C%ACAPI%E8%AF%B4%E6%98%8E)

## TODO

* 进一步校验客户端发送的数据，验证用户名和密码的合法性。

