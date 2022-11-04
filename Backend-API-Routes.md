# Backend API Routes

## Posts

| Feature                    | Route                          |
| -----------                | -----------                    |
| Get all posts   | ```GET /api/posts```           |
| Get all posts for a user   | ```GET /api/posts/current```           |
| Get a post by id           | ```GET /api/posts/:postId```       |
| Create a post              | ```POST /api/posts```          |
| Update a post by id        | ```PUT /api/posts/:postId```       |
| Delete a post by id        | ```DELETE /api/posts/:postId```    |

## Responses

| Feature                    | Route                          |
| -----------                | -----------                    |
| Get all responses for a user   | ```GET /api/responses/current```           |
| Get all responses for a post   | ```GET /api/posts/:postId/responses```           |
| Get a response by id           | ```GET /api/responses/:responseId```       |
| Create a response              | ```POST /api/posts/:postId/responses```          |
| Update a response by id        | ```PUT /api/responses/:responseId```       |
| Delete a response by id        | ```DELETE /api/responses/:responseId```    |

## Claps

| Feature                    | Route                          |
| -----------                | -----------                    |
| Get all claps for a post   | ```GET /api/posts/:postId/claps```           |
| Create a clap              | ```POST /api/posts/:postId/claps```          |
| Update a clap by id        | ```PUT /api/claps/:clapId```       |
| Delete a clap by id        | ```DELETE /api/claps/:clapId```    |