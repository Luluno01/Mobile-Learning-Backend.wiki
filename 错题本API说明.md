# 错题本API说明

## 主要功能

* [添加错题](#添加错题)
* [删除错题](#删除错题)
* [获取错题本](#获取错题本)

## 功能-API URL对应表

收藏夹API URL在用户系统API的下级，例如`/user/flawbook/`和`/user/flawbook/1/1/`，为了便于阐述，以下只给出`/user/flawbook`后的部分，如`/`和`/1/1/`。


| 功能（API名称） | API URL | GET | POST | PUT | DELETE |
| -------- | -------- | -------- | -------- | -------- | -------- |
| [添加错题](#添加错题)和[删除错题](#删除错题) | /\<type:int\>/\<id:int\>/ | 无 | 无 | 添加指定题目到错题本 | 从错题本中删除指定题目 |
| [获取错题本](#获取错题本) | / | 获取错题列表 | 无 | 无 | 无 |

## 功能使用

### 注意事项

1. 使用本功能要求用户已经登录。
2. 以下各个部分中，称对应功能的API地址为API URL。
3. 不按要求发送的请求，都可能得到`40x`和`50x`错误。
4. 以错误的`Method`发送请求将得到`400`或`405`错误。

### 添加错题

此功能的API URL为`/<type:int>/<id:int>/`，其中`type`和`id`的含义分别为**题目的类型**，和**题目的ID**，且均为一个非负整数。具体类型编号参照[题目类型说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E9%A2%98%E7%9B%AE%E7%B1%BB%E5%9E%8B%E8%AF%B4%E6%98%8E)。例如`/1/1/`表示类型为`1`，ID为`1`的题目。错题的上限默认为100，可修改`settings.py`中的`MAX_FLAW_SIZE`更改上限。

要向错题本中添加一个错题，只需向此功能的API URL发送一个`PUT`请求即可。

e.g. 向错题本中添加类型为`1`，ID为`1`的题目：
```
ajax({
  type: 'PUT',
  url: 'https://example.com/user/flawbook/1/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 错题数量已达上限将得到一个`409`错误。
2. 错题已经存在将得到一个`409`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 409   | 错题数量达到上限或错题已经存在 |

### 删除错题

此功能的API URL同添加错题，为`/<type:int>/<id:int>/`，其中`type`和`id`的含义分别为**题目的类型**，和**题目的ID**，且均为一个非负整数。具体类型编号参照题目类型编号（TODO: 新建题目类型编号文档）。例如`/1/1`表示类型为`1`，ID为`1`的题目。

要从错题本中删除一个错题，只需向此功能的API URL发送一个`DELETE`请求即可。

e.g. 从错题本中删除类型为`1`，ID为`1`的题目：
```
ajax({
  type: 'DELETE',
  url: 'https://example.com/user/flawbook/1/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 试图删除不存在的错题将可能得到一个`404`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 404   | 欲删除的错题不存在 |

### 获取错题本

此功能的API URL为`/`，无需携带类型和ID参数。

要获取所有错题，只需向`/`发送一个`GET`请求即可，服务器将返回一个二维数组，将其看为一个矩阵，则其每行为一个错题，第一列为题目类型，第二列为题目ID。

e.g.
```
ajax({
  type: 'GET',
  url: 'https://example.com/user/flawbook/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

若查询成功，则会返回一个二维数组，形式如下：
```
[
  [1, 1],
  [2, 3],
  ...
]
```
不妨称此数组为`flaw`，则数组`flaw`的一个元素为一个错题，每个错题`flaw[i]`的第一个元素`flaw[i][0]`为题目类型，第二个元素`flaw[i][1]`为题目ID。
