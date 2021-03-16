# API

状态码

200, 400, 401, 404, 500, ..

### 用户

- [ ] GET /user/emailexists

  email -> exists (true/false)

- [ ] POST /user/create

  name, email, password, avatarurl -> userid

- [ ] POST /user/login

  email, password -> (cookie: userid, token)

- [ ] GET /user/info

  userid -> (name, email, avatarurl)

- [ ] GET /user/update

  (cookie: token), name, avatarurl ->

- [ ] POST /user/logout

  (cookie: token) -> (clear cookie)

### 图床

- [ ] POST /uploadimg

  (cookie: token), [FILE] -> filename

- [ ] GET /img/filename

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

