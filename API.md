# API

状态码

200, 400, 401, 404, 500, ..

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

- [ ] GET /forum/listall

  -> list(title, firstcontent, category, id, author, time updated, likes, bkimg)

- [ ] GET /forum/listcategory

  category -> list(title, firstcontent, category, id, author, time updated, likes, bkimg)

### 故事

- [ ] GET /thread/read

  id -> title, category, author, likes, bkimg, list(author, content, time)

- [ ] POST /thread/new

  (cookie: token), title, category, content, bkimg -> id

- [ ] POST /thread/update

  (cookie: token), id, content ->

- [ ] GET /forum/categories

  -> list(category)

### AI生成

- [x] POST /storygen

  context -> ..

