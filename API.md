# API

状态码

200, 400, 401, 404, 500, ..



GET /user/usernameexists

username -> available/used

POST /user/create

username, password ->

POST /user/login

username, password -> token

POST /user/logout

token -> 

GET /forum/listall

-> list(title, category, id, author, time updated, likes)

GET /forum/listcategory

category -> list(title, category, id, author, time updated, likes)

GET /thread/read

id -> title, list(author, content, time)

POST /thread/new

token, title, category, content -> id

POST /thread/update

token, id, content ->



