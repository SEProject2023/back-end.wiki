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



---
(先做上面的这些吧)







###  搜索功能

搜索: GET /api/search
输入：搜索词
输出：搜索结果列表（包括问题、回答、用户等）
### 评论与评价

创建评论: POST /api/comments

输入：用户ID、回答ID、评论内容
输出：评论ID、创建状态信息
查看评论: GET /api/comments/{comment_id}

输入：评论ID
输出：评论内容、评论者、评论时间等

### 首页

获取首页: GET /api/home
输入：无
输出：包含热门问题、热门回答、推荐用户等的首页信息
### 个人主页

获取用户详情: GET /api/users/{user_id}

输入：用户ID
输出：用户信息、用户提问、用户回答等
编辑个人资料: PUT /api/users/{user_id}

输入：用户ID，需要修改的用户信息（例如昵称、简介等）
输出：修改状态信息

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
