## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + (main component)
    + `Footer`
      + `Github`
      + `LinkedIn`

+ `/`
  + AuthRoute that redirects to `/login` or `/chats`

## Unauthenticated User
The following routes, defined in `App`, will render above the `Footer`.
### Routes
+ `/login`
  + LoginForm (Email / Password)
+ `/signup`
  + SignUpForm (Email / Password / Name / Birthday)
## Authenticated User
### Main Component
+ `Main`
  + `Gear Icon`
    + `ConfigurationDropdown` (includes logout button)
  + `UserSearchBar`
    + `UserListDropDown`
  + `ChatListContainer`
    + `ChatListItem`
  + MessageForm
### Routes
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/new`
  + This route will be a page in which new chats are created via sending a message to a user or group of users
  + It will be the equivalent of the `/chat/` route except with no messages displayed
+ `/chat`
  + This route will be displaying a current chat. The chat id will be stored in local state.
  + MessageList
    + MessageListItem