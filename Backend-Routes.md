### HTML
+ `GET /staticPagesControler#root - load the page

### API Endpoints
### `users`
+ `GET /api/users` - gets users list
+ `POST /api/users` - sign up

### `session`
+ `POST/api/session` - log in
+ `DELETE /api/session` - log out

### `questions`
+ `GET /api/questions` - gets questions list
+ `GET /api/questions/:id` - gets a single question
+ `POST /api/questions` - creates a question
+ 'PATCH /api/questions` - edits a question (that belongs to the user)
+ `DELETE /api/questions` - removes a question (and associated answers)

### `answers`
+ `GET /api/answers/:questionId` - gets all answers for a question
+ `GET /api/answers/:id` - gets a single answer
+ `POST /api/answers/:questionId` - creates an answer for a question
+ 'PATCH /api/answers` - edits an answer (that belongs to the user)
+ `DELETE /api/answers` - removes an answer