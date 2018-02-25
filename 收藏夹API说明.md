# 收藏夹API说明

## 主要功能

* [添加收藏项](#添加收藏项)
* [删除收藏项](#删除收藏项)
* [获取收藏夹](#获取收藏夹)

## 功能-API URL对应表

收藏夹API URL在用户系统API的下级，例如`/user/favorite/`和`/user/favorite/1/1/`，为了便于阐述，以下只给出`/user/favorite`后的部分，如`/`和`/1/1/`。


| 功能（API名称） | API URL | GET | POST | PUT | DELETE |
| -------- | -------- | -------- | -------- | -------- | -------- |
| [添加收藏项](#添加收藏项)和[删除收藏项](#删除收藏项) | /\<type:int\>/\<id:int\>/ | 无 | 无 | 添加指定题目到收藏夹 | 从收藏夹删除指定题目 |
| [获取收藏夹](#获取收藏夹) | / | 获取收藏列表 | 无 | 无 | 无 |

## 功能使用

### 注意事项

1. 使用本功能要求用户已经登录。
2. 以下各个部分中，称对应功能的API地址为API URL。
3. 不按要求发送的请求，都可能得到`40x`和`50x`错误。
4. 以错误的`Method`发送请求将得到`400`或`405`错误。

### 添加收藏项

此功能的API URL为`/<type:int>/<id:int>/`，其中`type`和`id`的含义分别为**题目的类型**，和**题目的ID**，且均为一个非负整数。具体类型编号参照[题目类型说明](https://github.com/Luluno01/Mobile-Learning-Backend/wiki/%E9%A2%98%E7%9B%AE%E7%B1%BB%E5%9E%8B%E8%AF%B4%E6%98%8E)。例如`/1/1/`表示类型为`1`，ID为`1`的题目。收藏项的上限默认为100，可修改`settings.py`中的`MAX_FAVO_SIZE`更改上限。

要添加一个收藏项，只需向此功能的API URL发送一个`PUT`请求即可。

e.g. 向收藏夹中添加类型为`1`，ID为`1`的题目：
```
ajax({
  type: 'PUT',
  url: 'https://example.com/user/favorite/1/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 收藏项数量已达上限将得到一个`409`错误。
2. 收藏项已经存在将得到一个`409`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 409   | 收藏数量达到上限或收藏项已经存在 |

### 删除收藏项

此功能的API URL同添加收藏项，为`/<type:int\>/<id:int>/`，其中`type`和`id`的含义分别为**题目的类型**，和**题目的ID**，且均为一个非负整数。具体类型编号参照题目类型编号（TODO: 新建题目类型编号文档）。例如`/1/1/`表示类型为`1`，ID为`1`的题目。

要删除一个收藏项，只需向此功能的API URL发送一个`DELETE`请求即可。

e.g. 从收藏夹中删除类型为`1`，ID为`1`的题目：
```
ajax({
  type: 'DELETE',
  url: 'https://example.com/user/favorite/1/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

**Error Codes:**

1. 试图删除不存在的收藏项将可能得到一个`404`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 404   | 欲删除的收藏项不存在 |

### 获取收藏夹

此功能的API URL为`/`，无需携带类型和ID参数。

要获取所有收藏项，只需向`/`发送一个`GET`请求即可，服务器将返回一个二维数组，将其看为一个矩阵，则其每行为一个收藏项，第一列为题目类型，第二列为题目ID。

e.g.
```
ajax({
  type: 'GET',
  url: 'https://example.com/user/favorite/',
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
不妨称此数组为`fav`，则数组`fav`的一个元素为一个收藏项（题目），每个收藏项`fav[i]`的第一个元素`fav[i][0]`为题目类型，第二个元素`fav[i][1]`为题目ID。
