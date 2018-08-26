# React Backend Service
Backend service build with Node.JS, Express.js, MySQL and Sequelize ORM.

## Swagger API documentation
`https://app.swaggerhub.com/apis/MajesticDevelopers/ReactAPI/1.0.0`


## Available API endpoint (so far)

### Public
- Method: `POST`,
- URL: `/api/v1/public/user_authenticate`,
- Body: `{
	"email":"lorem.ipsum@gmail.com"
}`

### Secured
#### Get all posts
- Method: `GET`,
- URL: `api/v1/secured/posts`
- Body: `empty`
#### Add new post
- Method: `POST`,
- URL: `api/v1/secured/add_new_post`,
- Body: `{
	"authorId": 1,
	"content": "Hello world"
}`
#### Update post
- Method: `PATCH`,
- URL: `api/v1/secured/update_post/:id`,
- Body: `{
	"content": "Hello everyone"
}`
#### Delete post
- Method: `DELETE`,
- URL: `api/v1/secured/delete_post/:id`,
- Body: `empty`

