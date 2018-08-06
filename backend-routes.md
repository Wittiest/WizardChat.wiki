# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id`
  + JSON object with current user's information
+ `POST /api/users`
  + Sign up
+ `POST /api/user_search`
  + JSON object with user_id keys and values as objects containing first/last names of users matching query
+ `GET api/users/:user_id/chats`
  + JSON object with all chat's associated with a user
    + includes data of chat id, name, newest message for preview

### `session`
+ `POST /api/session`
  + log in
+ `DELETE /api/session`
  + log out

### `chats`
+ `GET /api/chats/:id`
  + JSON object of chat's users, messages, name
+ `POST /api/chats`
  + Creates new chat as either group chat or direct message
+ `PATCH/PUT /api/chats/:id`
  + Change chat name, add members, leave chat

### `messages`
+ `POST /api/chats/:chat_id/messages`
  + A user will post a message to the joins table through a route nested under chats
