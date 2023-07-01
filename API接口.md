# User APIs

### 用户注册与登录

##### **1.注册** 

请求方式：POST /api/users/register

输入值：

| 参数名   | 参数类型 | 描述     |
| -------- | -------- | -------- |
| username | string   | 用户名   |
| password | string   | 用户密码 |
| email    | string   | 电子邮件 |

返回值：

| 参数名     | 参数类型 | 描述            |
| ---------- | -------- | --------------- |
| user_id    | integer  | 用户ID          |
| status     | string   | 注册状态信息    |

##### **2.登录** 

请求方式：POST /api/users/login

输入值：

| 参数名   | 参数类型 | 描述     |
| -------- | -------- | -------- |
| username | string   | 用户名   |
| password | string   | 用户密码 |

返回值：

| 参数名   | 参数类型 | 描述           |
| -------- | -------- | -------------- |
| user_id  | integer  | 用户ID         |
| token    | string   | 用户认证token |
| status   | string   | 登录状态信息   |

##### **3.退出登录**

请求方式：POST /api/users/logout

| 参数名   | 参数类型 | 描述     |
| -------- | -------- | -------- |
| -        | -        | -        |

返回值：

| 参数名   | 参数类型 | 描述           |
| -------- | -------- | -------------- |
| status   | string   | 退出登录状态   |
| message  | string   | 状态信息描述   |


### 提问功能

##### **4.创建问题** 

请求方式：POST /api/questions

输入值：

| 参数名      | 参数类型 | 描述     |
| ----------- | -------- | -------- |
| asker_id    | integer  | 用户ID   |
| title       | string   | 问题标题 |
| description | string   | 问题描述 |
| tags        | string   | 相关标签 |

返回值：

| 参数名     | 参数类型 | 描述           |
| ---------- | -------- | -------------- |
| question_id| integer  | 问题ID         |
| status     | string   | 创建状态信息   |

##### **5.查看问题** 

请求方式：GET /api/questions/{question_id}

| 参数名      | 参数类型 | 描述     |
| ----------- | -------- | -------- |
| question_id | integer  | 问题ID   |

无输入值。

返回值：

| 参数名      | 参数类型 | 描述     |
| ----------- | -------- | -------- |
| title       | string   | 问题标题 |
| description | string   | 问题描述 |
| asker       | string   | 提问者   |
| answers     | array    | 相关回答 |

### 回答功能

##### **6.创建回答** 

请求方式：POST /api/answers

输入值：

| 参数名   | 参数类型 | 描述       |
| -------- | -------- | ---------- |
| user_id  | integer  | 用户ID     |
| question_id | integer | 问题ID    |
| content  | string   | 回答内容   |

返回值：

| 参数名     | 参数类型 | 描述           |
| ---------- | -------- | -------------- |
| answer_id  | integer  | 回答ID         |
| status     | string   | 创建状态信息   |

##### **7.查看回答** 

请求方式：GET /api/answers/{answer_id}

| 参数名    | 参数类型 | 描述     |
| --------- | -------- | -------- |
| answer_id | integer  | 回答ID   |

无输入值。

返回值：

| 参数名    | 参数类型 | 描述     |
| --------- | -------- | -------- |
| content   | string   | 回答内容 |
| responder | string   | 回答者   |
| time      | datetime | 回答时间 |

##### **8.请求大模型（ChatGLM）解答**

请求方式：POST /api/questions/{question_id}/get_chatglm_answer

| 参数名    | 参数类型 | 描述             |
| --------- | -------- | ---------------- |
| question_id | integer | 问题ID |

无输入值。

返回值：

| 参数名     | 参数类型 | 描述           |
| ---------- | -------- | -------------- |
| response   | string   | 大模型的回答     |
| status     | integer  | 大模型服务器的状态码 |
| time       | datetime | 大模型服务器返回回答的时间 |

ps:将问题ID作为URL的一部分，通过POST请求发送给后端服务器。然后，后端服务器将问题转换为查询指令，并发送给大模型服务器。大模型服务器的回答被后端服务器接收并保存在数据库中，同时这个回答也被返回给前端。



### 首页

##### **9.获取首页** 

请求方式：GET /api/home

无输入值。

返回值：

（因为数据太少，最初版本按照时间顺序，而不是按照访问热度、回答数排序）

| 参数名    | 参数类型 | 描述     |
| --------- | -------- | -------- |
| questions | array    | 问题列表 |
| answers   | array    | 用户回答列表 |
| chatglm_answers | array    | chatglm回答列表 |



问题列表`questions`中的每个元素：

| 参数名      | 参数类型 | 描述       |
| ----------- | -------- | ---------- |
| id | integer  | 问题ID     |
| title       | string   | 问题标题   |
| asker       | string   | 提问者名字 |

回答列表`answers`中的每个元素：

| 参数名      | 参数类型 | 描述       |
| ----------- | -------- | ---------- |
| id   | integer  | 回答ID     |
| content     | string   | 回答内容   |
| responder   | string   | 回答者名字 |

回答列表`chatglm_answers`中的每个元素：

| 参数名      | 参数类型 | 描述       |
| ----------- | -------- | ---------- |
| id   | integer  | chatglm回答ID     |
| content     | string   | 回答内容   |



---


### 个人主页

##### **10.获取用户详情** 

请求方式：GET /api/users/{user_id}



| 参数名  | 参数类型 | 描述   |
| ------- | -------- | ------ |
| user_id | integer  | 用户ID |

无输入值。

返回值：

| 参数名         | 参数类型 | 描述         |
| -------------- | -------- | ------------ |
| user_info      | object   | 用户信息     |
| user_questions | array    | 用户提问列表 |
| user_answers   | array    | 用户回答列表 |



用户信息`user_info`中的元素：

| 参数名    | 参数类型 | 描述       |
| --------- | -------- | ---------- |
| user_id   | integer  | 用户ID     |
| username  | string   | 用户名字   |
| bio       | string   | 用户简介   |

用户提问列表`user_questions`中的每个元素：

| 参数名      | 参数类型 | 描述       |
| ----------- | -------- | ---------- |
| question_id | integer  | 问题ID     |
| title       | string   | 问题标题   |

用户回答列表`user_answers`中的每个元素：

| 参数名      | 参数类型 | 描述       |
| ----------- | -------- | ---------- |
| answer_id   | integer  | 回答ID     |
| content     | string   | 回答内容   |



##### **11.编辑个人资料** 

请求方式：PUT /api/users/{user_id}

输入值：

| 参数名    | 参数类型 | 描述               |
| --------- | -------- | ------------------ |
| user_id   | integer  | 用户ID             |
| user_info | object   | 需要修改的用户信息 |

返回值：

| 参数名 | 参数类型 | 描述         |
| ------ | -------- | ------------ |
| status | string   | 修改状态信息 |





### 搜索功能

##### **12.搜索** 

请求方式：GET /api/search

输入值：

| 参数名     | 参数类型 | 描述   |
| ---------- | -------- | ------ |
| search_term| string   | 搜索词 |

返回值：

| 参数名        | 参数类型 | 描述               |
| ------------- | -------- | ------------------ |
| search_results| array    | 搜索结果列表       |

搜索结果列表`search_results`中的每个元素：

| 参数名        | 参数类型 | 描述                           |
| ------------- | -------- | ------------------------------ |
| category      | string   | 结果类型（问题/回答/用户等）   |
| id            | integer  | 结果ID                         |
| title/content | string   | 结果标题或者内容               |
| user          | string   | 问题的提问者/回答的回答者/用户名 |

具体展示哪些字段取决于`category`。比如对于问题，可能有`id`，`title`，`user`。对于用户，可能只有`id`，`user`。

注意：这里的设计可能需要后端进行比较复杂的查询和数据格式化，因为它需要在多个模型（如问题、回答、用户等）中进行搜索，并按一定的格式返回结果。对于大型项目来说，可能需要引入专门的搜索引擎（如ElasticSearch）来处理这种复杂的搜索需求。







---

### 评论与评价

创建评论: POST /api/comments

输入：用户ID、回答ID、评论内容
输出：评论ID、创建状态信息
查看评论: GET /api/comments/{comment_id}

输入：评论ID
输出：评论内容、评论者、评论时间等



### 消息通知

获取消息列表: GET /api/notifications

输入：用户ID
输出：该用户的所有消息通知列表
创建消息推送: POST /api/notifications

输入：接收者用户ID、消息内容
输出：消息ID、创建状态信息

### 标签分类

创建标签: POST /api/tags

输入：标签名
输出：标签ID、创建状态信息
查看标签: GET /api/tags/{tag_id}

输入：标签ID
输出：标签名、包含该标签的问题列表

### 举报与审核

创建举报: POST /api/reports

输入：用户ID、被举报的内容ID（可能是问题、回答或评论）、举报理由
输出：举报ID、创建状态信息
查看举报: GET /api/reports/{report_id}

输入：举报ID
输出：举报者、被举报的内容、举报理由、举报状态等
