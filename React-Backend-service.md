# React Backend Service
Backend service build with Node.JS, Express.js, MySQL and Sequelize ORM.

## Swagger API documentation
`https://app.swaggerhub.com/apis/MajesticDevelopers/ReactAPI/1.0.0`


## Available API endpoint (so far)

## Only for POSTMAN (or any kind of REST managers)

### Assets Type
- Method: `POST`,
- URL: `/postman/asset_type/new`,
- BODY: `{
	"type":"avatar-image"
}`

## Public

### User
- Method: `POST`,
- URL: `/api/v1/public/user_authenticate`,
- Body: `{
	"email":"lorem.ipsum@gmail.com"
}`

## Secured

### Posts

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



### User

#### Get user details
- Method: `GET`,
- URL: `api/v1/secured/user/:id`
- Body: `empty`

#### Update user details
- Method: `PATCH`,
- URL: `api/v1/secured/user/:id`,
- Body: `{
	"firstName":"John",
	"lastName": "Doe"
}`

### Followers

#### Get followers for user
- Method: `GET`,
- URL: `api/v1/secured/followers/:id`,

#### Add new follower
- Method: `POST`,
- URL: `api/v1/secured/add_new_follower`,
- Body: `{
        "userId": 1,
        "followerId: 3
}`

#### Remove follower
- Method: `DELETE`,
- URL: `api/v1/secured/remove_follower`,
- Body: `{
        "userId": 1,
        "followerId: 3
}`




### Comments

#### Add new comment
- Method: `POST`,
- URL: `api/v1/secured/add_new_comment`
- Body: `{
        "postId": "1",
        "authorId": "2",
        "content"": "lorem ipsum"
}`

#### Remove comment
- Method: `DELETE`,
- URL: `api/v1/secured/delete_comment/:id`

#### Get comments by post id
- Method: `GET`,
- URL: `api/v1/secured/comment/:postId`


### Asset

#### Upload asset
- Method: `POST`,
- URL: `api/v1/secured/file_upload/:userId/:typeId`,
- Body: `formData`*
- Params: 
* *  `type of asset (avatar-image, background-image, etc.)`, 
* * `user ID`


## 
*How to prepare file to send
`const formData = new FormData()`
`formData.append('file', file)`


#### Get assets by type and userID
- Method: `GET`,
- URL: `api/v1/secured/assets/:userId/:typeId`,
- Body: `empty`


