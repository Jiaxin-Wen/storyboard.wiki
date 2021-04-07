# API

状态码

200, 400, 401, 404, 500, ..

### TODO

- 新增类别
  - 接口ready
- fork
  - 一个message点击fork要显示该节点孩子的list
    - TODO: 要显示哪些信息
- 故事点赞
- 故事的导出

### 用户

- [x] GET /user/emailexists

  email -> exists (true/false)

- [x] POST /user/create

  name, email, password, avatarurl -> userid

- [x] POST /user/login

  email, password -> (cookie: userid, token)

- [x] GET /user/info

  userid -> (name, email, avatarurl)

- [x] GET /user/update

  (cookie: token), name, avatarurl ->

- [x] POST /user/logout

  (cookie: token) -> (clear cookie)

### 图床

- [x] POST /img/upload

  (cookie: token), [FILE] -> filename

- [x] GET /img/filename

  -> [FILE]

### 故事列表

- [x] GET /forum/listall

  -> list(title, firstcontent, category, id, author, time updated, likes, bkimg)

- [x] GET /forum/listcategory

  category -> list(title, firstcontent, category, id, author, time updated, likes, bkimg)	

### 故事

- [x] GET /thread/read

  id -> title, category, author, likes, bkimg, content`list(author, content, time)`

- [x] POST /thread/new

  (cookie: token), title, category, content, bkimg -> id

- [x] POST /thread/update

  (cookie: token), id, content ->

- [x] GET /forum/categories

  -> list(category)

### AI生成

- [x] POST /storygen

  context -> ..

