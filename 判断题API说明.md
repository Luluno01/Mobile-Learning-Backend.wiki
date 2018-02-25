# 判断题API说明

## 主要功能

* [获取题目列表](#获取题目列表)
* [获取题目信息](#获取题目信息)
* [反馈答题情况](#反馈答题情况)

## 功能-API URL对应表

判断题API的根URL为`/true-or-false-question`，为了便于阐述，以下只给出`/true-or-false-question`后的部分。


| 功能（API名称） | API URL | GET | POST | PUT | DELETE |
| -------- | -------- | -------- | -------- | -------- | -------- |
| [获取题目列表](#获取题目列表) | /list/\<type:int\>/ | 获取指定分类的题目列表 | 无 | 无 | 无 |
| [获取题目信息](#获取题目信息) | /simple/\<id:int\>/和/full/\<id:int\>/ | 获取题目简略信息和完整信息 | 无 | 无 | 无 |
| [反馈答题情况](#反馈答题情况) | /validate/\<question:int\>/\<answer:bool\>/ | 无 | 反馈答题情况 | 无 | 无 |

## 功能使用

### 注意事项

1. 以下各个部分中，称对应功能的API地址为API URL。
2. 不按要求发送的请求，都可能得到`40x`和`50x`错误。
3. 以错误的`Method`发送请求将得到`400`或`405`错误。

### 获取题目列表

参数表：

| 参数名称 | 参数类型 | 必需 | 默认值 | 参数含义 | 备注 |
| -------- | ------- | --- | ------ | ------- | ---- |
| type     | int     | 否  |        | 题目的类型 | 类型编号参照题目类型编号（TODO: 新建题目类型编号文档）|

此功能的API URL为`/list/<type:int>/`，其中`type`为可选参数，其含义为**题目的类型**，且为一个正整数。具体类型编号参照题目类型编号（TODO: 新建题目类型编号文档）；若不指定`type`参数，则获取**所有**题目的简略信息列表。例如`/list/1/`表示获取类型为`1`的题目的简略信息列表；`/list/`表示获取所有题目的简略信息列表。

要获取题目列表，只需向此功能的API URL发送一个`GET`请求即可。

e.g. 获取类型为`1`的题目的简略信息列表：

```
ajax({
  type: 'GET',
  url: 'https://example.com/true-or-false-question/list/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

若获取成功，服务器将返回如下格式的数组：

```
[
  {
    "id": 1,
    "question_text": "施明辉老师是厦大最棒的老师",
    "category": 1,
    "topic": [
      "国际形势",
      ...
    ],
    "accuracy": 1.0,
    "visit_count": 32767,
    "source": "某政治书",
    "entry_date": 1519481280000.0
  },
  ...
]
```

此数组的一个元素为一个题目对象，题目对象的成员列表如下：

| 成员 | 类型 | 含义 |
| ---- | --- | ---- |
| id   | number | 题目的ID |
| question_text | string | 题干内容 |
| category | number | 题目类型 |
| topic | Array | 题目涉及的知识点构成的数组 |
| accuracy | number | 根据用户反馈统计的答题正确率 |
| visit_count | number | 题目的访问量 |
| source | string | 题目来源 |
| entry_date | number | 题目录入时间（毫秒） |

**Error Codes:**

一般情况下，本API不会返回错误，即使查询不存在的分类的题目也会返回一个空的数组。

### 获取题目信息

参数表：

| 参数名称 | 参数类型 | 必需 | 默认值 | 参数含义 | 备注 |
| -------- | ------- | --- | ------ | ------- | ---- |
| id       | int     | 是  |        | 题目的ID |      |

此功能的API URL为`/simple/<id:int>/`和`/full/<id:int>/`，前者获取简略信息，后者获取完整信息。其中`id`为**题目的ID**，且为一个正整数。

#### 获取简略信息

要获取指定题目的简略信息，只需向`/simple/<id:int>/`发送一个`GET`请求即可。

e.g. 获取ID为`1`的题目的简略信息：

```
ajax({
  type: 'GET',
  url: 'https://example.com/true-or-false-question/simple/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

若查询成功，服务器将返回如下格式的题目对象：

```
{
  "id": 1,
  "question_text": "施明辉老师是厦大最棒的老师",
  "category": 1,
  "topic": [
    "国际形势",
    ...
  ],
  "accuracy": 1.0,
  "visit_count": 32767,
  "source": "某政治书",
  "entry_date": 1519481280000.0
}
```

此题目对象的成员列表如下：

| 成员 | 类型 | 含义 |
| ---- | --- | ---- |
| id   | number | 题目的ID |
| question_text | string | 题干内容 |
| category | number | 题目类型 |
| topic | Array | 题目涉及的知识点构成的数组 |
| accuracy | number | 根据用户反馈统计的答题正确率 |
| visit_count | number | 题目的访问量 |
| source | string | 题目来源 |
| entry_date | number | 题目录入时间（毫秒） |

#### 获取完整信息

参数表：

| 参数名称 | 参数类型 | 必需 | 默认值 | 参数含义 | 备注 |
| -------- | ------- | --- | ------ | ------- | ---- |
| id       | int     | 是  |        | 题目的ID |      |

要获取指定题目的完整信息，只需向`/full/<id:int>/`发送一个`GET`请求即可。

e.g. 获取ID为`1`的题目的完整信息：

```
ajax({
  type: 'GET',
  url: 'https://example.com/true-or-false-question/full/1/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

若查询成功，服务器将返回如下格式的题目对象：

```
{
  "id": 1,
  "question_text": "施明辉老师是厦大最棒的老师",
  "answer": true,
  "resolution": "显然",
  "category": 1,
  "topic": [
    "国际形势",
    ...
  ],
  "accuracy": 1.0,
  "visit_count": 32767,
  "source": "某政治书",
  "entry_date": 1519481280000.0
}
```

此题目对象的成员列表如下：

| 成员 | 类型 | 含义 |
| ---- | --- | ---- |
| id   | number | 题目的ID |
| question_text | string | 题干内容 |
| answer | string | 题目的参考答案 |
| resolution | string | 题目的解析 |
| category | number | 题目类型 |
| topic | Array | 题目涉及的知识点构成的数组 |
| visit_count | number | 题目的访问量 |
| accuracy | number | 根据用户反馈统计的答题正确率 |
| source | string | 题目来源 |
| entry_date | number | 题目录入时间（毫秒） |

**Error Codes:**

1. 查询不存在的题目将得到一个`404`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 404   | 指定的题目不存在 |

### 反馈答题情况

参数表：

| 参数名称 | 参数类型 | 必需 | 默认值 | 参数含义 | 备注 |
| -------- | ------- | --- | ------ | ------- | ---- |
| question | int     | 是  |        | 题目的ID |      |
| answer   | bool    | 是  |        | 用户所选的答案 |      |

此功能的API URL为`/validate/<question:int>/<answer:bool>`，其中`question`和`answer`的含义分别为**题目的ID**和用户所选的**题目的答案**，且前者为一个正整数，后者为布尔型，其取值为`true`、`false`、`True`和`False`中的其中一个（`true`与`True`等价，`false`与`False`等价）。例如`/validate/1/true/`表示用户判断ID为`1`的题目为正确。参数`question`和`answer`还可以通过表单或请求体提交而不在API URL中指定，若不在API URL中指定，则使用的API URL应为`/validate/`。

反馈的情况将计入题目访问人次中。

要反馈用户的答题情况，只需向此功能的API URL发送一个`POST`请求即可。

e.g. 用户判断ID为`1`的题目为正确：

```
// Example 1
ajax({
  type: 'POST',
  url: 'https://example.com/true-or-false-question/validate/1/true/',
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});

// Example 2
ajax({
  type: 'POST',
  url: 'https://example.com/true-or-false-question/validate/',
  data: {question: 1, answer: true}, // Post as a JSON object
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});

// Example 3
ajax({
  type: 'POST',
  url: 'https://example.com/true-or-false-question/validate/',
  dataType: 'form',
  data: {question: 1, answer: true}, // Post as a form. Formated form string: `question=1&answer=true`
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});

// Example 4
ajax({
  type: 'POST',
  url: 'https://example.com/true-or-false-question/validate/',
  dataType: 'form',
  data: {json: {question: 1, answer: true}}, // Post as a form. Formated form string: `json={\"question\":1,\"answer\":true}`
  success: function(args) {
    // Do something here
  },
  error: function(args) {
    // Do something here
  }
});
```

若反馈成功，服务器将返回`200`。

**Error Codes:**

1. 反馈一个不存在的题目将得到一个`404`错误。
2. 反馈的答案的类型不是布尔型将得到一个`400`错误。

| 状态码 | 导致此状态的原因 |
| ----- | --------------- |
| 400   | 答案类型非法     |
| 404   | 指定的题目不存在 |