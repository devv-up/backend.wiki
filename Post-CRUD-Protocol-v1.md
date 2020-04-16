# Post CRUD Protocol v1
Authrization and postPhoto are not implemented at the moment.

## Post

### GET /posts
- Input
	- queryParameters (Optional)
		- page: Integer (default: 20)
		- pageSize: Integer (default: 1)
		- category: String
		- tags: String (ex: typescript,vue,react)
		- startDate String (Date)
		- endDate: String (Date)
		- timeOfDay: Integer
		- location: String
- Output
	- Success (Status Code: 200)
        - `Post` objects
            - id: Integer
            - title: String
            - content: String
            - location: String
            - capacity: Integer
            - date: String (Date)
            - timeOfDay: Integer
            - createdDate: String (DateTime)
            - author: `User` object
            - category: `Category` object
            - tags: `Tag` objects
	- Failed (Status Code: 400)
		- detail: String (Error Message)

### GET /posts/{post_id}
- Input
	- pathParameter (required)
		- post_id: Integer
- Output
	- Success (Status Code: 200)
		- `Post` object
			- id: Integer
			- title: String
			- content: String
			- location: String
			- capacity: Integer
			- date: String (Date)
			- timeOfDay: Integer
			- createdDate: String (DateTime)
			- author: `User` object
			- category: `Category` object
			- tags: `Tag` objects
			- comments: `Comment` objects
	- Failed (Status Codes: 400, 404)
		- detail: String (Error Message)

### POST /posts
- Input (Multipart/form-data)
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
	- bodyParameters
		- title: String
		- content: String
		- location: String
		- capacity: Integer
		- date: String (Date)
		- timeOfDay: Integer
		- postPhoto: Binary Data
		- category: Integer (`Category` id)
		- tags: String[] (`Tag` titles)
- Output
	- Success (Status Code: 201)
		- createdPostId: Integer
	- Failed (Status Code: 400)
		- detail: String (Error Message)

### PATCH /posts/{post_id}
- Input
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
 	- pathParameter (required)
		- post_id: Integer
	- bodyParameters (required)
		- title: String
		- content: String
		- location: String
		- capacity: Integer
		- date: String (Date)
		- timeOfDay: Integer
		- tags: String[] (`Tag` titles)

- Output
	- Success (Status Code: 200)
		- detail: String (Success Message)
	- Failed (Status Code: 400, 404)
		- detail: String (Error Message)

### DELETE /posts/{post_id}
- Input
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
	- pathParameter (required)
		- post_id: Integer
- Output
	- Success (Status Code: 204)
		- detail: String (Success Message)
	- Failed (Status Code: 400, 404)
		- detail: String (Error Message)


## Comment

### POST /posts/comments
- Input
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
	- bodyParameters (required)
		- content: String
		- post: Integer (`Post` id)
		- parentComment: Integer (`Comment` id; Optional)
- Output
	- Success (Status Code: 201)
		- createdCommentId: Integer
	- Failed (Status Code: 400)
		- detail: String (Error Message)

### PUT /posts/comments/{comment_id}
- Input
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
	- pathParameter (required)
		- comment_id: Integer
	- bodyParameter
		- content: String
- Output
	- Success (Status Code: 200)
		- detail: String (Success Message)
	- Failed (Status Code: 400, 404)
		- detail: String (Error Message)

### DELETE /posts/comments/{post_id}
- Input
	- Header
		- Authorization: String (ex: JWT w39usfj2.fj29sa.9asw2usd)
	- pathParameter (required)
		- comment_id: Integer
- Output
	- Success (Status Code: 204)
		- detail: String (Success Message)
	- Failed (Status Code: 400, 404)
		- detail: String (Error Message)

## Category

### GET /categories
- Output
	- Success (Status Code: 200)
        - `Category` objects
            - id: Integer
            - title: String

## Tag

### GET /tags
- Output
	- Success (Status Code: 200)
        - `Tag` objects
            - id: Integer
            - title: String


