# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users`
  + JSON object with user_id keys and values as objects containing first/last names for the User Search feature
+ `GET /api/users/:id`
  + JSON object with current user's information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `chats`
+ `GET /api/chats/:id`
  + JSON object of chat's users, messages, name
+ `GET /api/chats/:user_id`
  + JSON object with all chat's associated with user
    + includes data of chat id, name, newest message for preview
+ `POST /api/chats`
  + Creates new chat as either group chat or direct message
+ `PATCH/PUT /api/chats/:id`
  + Change chat name, add members, leave chat

### `messages`
+ `POST /api/chats/:chat_id/messages`
