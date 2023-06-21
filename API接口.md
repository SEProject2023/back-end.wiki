# User APIs

1. 用户注册与登录

注册: POST /api/users/register

输入：用户名、密码、电子邮件等
输出：用户ID、注册状态信息等
登录: POST /api/users/login

输入：用户名、密码
输出：用户ID、Token、登录状态信息等
2. 提问功能

创建问题: POST /api/questions

输入：用户ID、问题标题、问题描述、相关标签等
输出：问题ID、创建状态信息等
查看问题: GET /api/questions/{question_id}

输入：问题ID
输出：问题标题、问题描述、提问者、相关回答等
3. 回答功能

创建回答: POST /api/answers

输入：用户ID、问题ID、回答内容等
输出：回答ID、创建状态信息等
查看回答: GET /api/answers/{answer_id}

输入：回答ID
输出：回答内容、回答者、回答时间、相关评论等
4. 大模型解答

获取初步答案: POST /api/chatglm/ask
输入：问题内容
输出：大模型的初步答案
5. 搜索功能

搜索: GET /api/search
输入：搜索词
输出：搜索结果列表（包括问题、回答、用户等）
6. 评论与评价

创建评论: POST /api/comments

输入：用户ID、回答ID、评论内容
输出：评论ID、创建状态信息
查看评论: GET /api/comments/{comment_id}

输入：评论ID
输出：评论内容、评论者、评论时间等

7. 首页

获取首页: GET /api/home
输入：无
输出：包含热门问题、热门回答、推荐用户等的首页信息
8. 个人主页

获取用户详情: GET /api/users/{user_id}

输入：用户ID
输出：用户信息、用户提问、用户回答等
编辑个人资料: PUT /api/users/{user_id}

输入：用户ID，需要修改的用户信息（例如昵称、简介等）
输出：修改状态信息
9. 消息通知

获取消息列表: GET /api/notifications

输入：用户ID
输出：该用户的所有消息通知列表
创建消息推送: POST /api/notifications

输入：接收者用户ID、消息内容
输出：消息ID、创建状态信息
10. 标签分类

创建标签: POST /api/tags

输入：标签名
输出：标签ID、创建状态信息
查看标签: GET /api/tags/{tag_id}

输入：标签ID
输出：标签名、包含该标签的问题列表
11. 举报与审核

创建举报: POST /api/reports

输入：用户ID、被举报的内容ID（可能是问题、回答或评论）、举报理由
输出：举报ID、创建状态信息
查看举报: GET /api/reports/{report_id}

输入：举报ID
输出：举报者、被举报的内容、举报理由、举报状态等
