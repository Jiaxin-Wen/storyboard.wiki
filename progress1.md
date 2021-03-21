> 在Progress Report 1中，请各位同学描述以下几个方面：
>
> 1. 当前的进展有哪些，与预期的Schedule相比如何？如果有前端，可以给出前端截图；有后端可以给出后端实现的接口或结构；数据处理可以给出当前处理了哪些数据并做了何种预处理，模型的query机制设计可以给出设计思路以及一些具体的case。
> 2. 现阶段遇到过哪些困难，目前尚未解决或是花费的时间超出预期？
> 3. 之后四周的时间安排是否会发生变化？

## iSOA进度汇报1

>  周知谦，温佳鑫, 2031/3/21

### 项目进展

完成了故事板基本界面的制作

实现了用户系统

- 后端维护session和cookie

- 支持用户注册、登录、登出
- 用户可以设置自己的密码、nickname, 头像
- 根据登录状态控制接口的权限

实现了基本的故事板系统

- 用户可以查看故事列表
- 阅读某个故事
- 创建新故事
- 续写故事（系统提供了较为初步的智能续写功能）

前后端已在实验室服务器上初步部署完成测试。

> 由于是在实验室服务器上部署，部署并不稳定，可能会随时切换服务器，因此并未提供网址。

完全完成了预计进度。

#### 前端

> 仅介绍主要界面，登录、注册、头像设置等琐碎界面不作介绍。

故事列表（主界面）

<img src="pic/screenshot2.jpg" alt="ui1" style="zoom:50%;" />

故事正文

<img src="pic/screenshot1.jpg" alt="ui1" style="zoom: 33%;" />

创建故事

<img src="pic/screenshot4.jpg" alt="ui1" style="zoom:50%;" />

故事智能续写

<img src="pic/screenshot3.jpg" alt="ui1" style="zoom:50%;" />

#### 后端

##### 接口

url分为五个部分

- /user: 实现user相关的接口，包括注册、登录、登出、返回用户信息、设置用户头像等
- /forum: 实现主页面相关的接口，包括返回已创建的全部故事，或某个指定类别的全部故事，创建新的类别等
- /img: 实现图床相关的接口，包括图片的上传、下载
- /thread: 实现故事相关的接口，包括故事创建，故事阅读，故事续写等
- /ai: 实现智能补全相关的接口，即向cpm的api请求，并返回

详细的接口文档连接如下（如果不能打开请联系我们😀：

https://documenter.getpostman.com/view/14809789/Tz5wVuBW

##### 数据库架构

数据库目前有四张表：

- user表：存储用户的信息

- story表：存储故事的信息

- category表：存储故事类别

- message表：存储用户发送的消息

各表的具体内容、关联关系如下图所示

![image-20210321211354660](pic/image-20210321211354660.png)

##### 模型query

目前的query就是输入框中的内容，目前还未对query机制做更详细的设计。

后续会用一些常见的summary方法，将整个context压缩后输入。

- Keep the last R=200 tokens to ensure local consistency
- summarize the preceding sentences into N=5 sentences
- concatenate them

### 遇到的困难

#### 智能补全功能

##### 薅羊毛的正确方式

cpm的后端接口访问检查做的很全面，cookie中检查登录状态的connect.sid会每天更新。

为了避免将connect.sid硬编码在代码中，并每天手动更新，我需要找到自动获取connect.sid的方法。

通过观察登录过程中的request发送情况，我发现期间有一个302设置了connect.sid，结合cookie中的微信登录信息，终于实现了connect.sid的自动更新 。

##### cpm的奇怪输出

cpm的api对于进行到句子末尾的输入会有奇怪的返回，这一点我在demo中没有发现。

还在迷惑中。。。

<img src="pic/image-20210321213626252.png" alt="image-20210321213626252" style="zoom:50%;" />

### 时间安排

由于进度较为理想，估计不会发生变化。
