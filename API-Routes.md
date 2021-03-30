## Index
* ```GET /``` - populate all instruments

## Sessions
User authorization
* ```GET /api/session``` - get/restore current session
* ```POST /api/session``` - login user via credentials
* ```DELETE /api/session``` - logout user/clear session user

## Users
* ``` POST /api/users``` - signup/create new user
* ``` GET /api/users/:id/aag``` - get ask-a-guru

## AAG
* ```GET /api/aags``` - get all ask-a-gurus
* ```POST /api/aags``` - create a new ask-a-guru
* ```POST /api/aag/:id``` - edit your ask-a-guru
* ```DELETE /api/aag/:id``` - delete a ask-a-guru (including comments and like on ask-a-guru)
* ```POST /api/aag/:id/comment``` - create a new comment on a ask-a-guru

## Categories
* ```GET /api/category/<<category-name>>``` - get all ask-a-gurus for specific category on categories page
* ```GET /api/category/<<category-name>>/:id``` - get a single ask-a-guru details in a specific category


