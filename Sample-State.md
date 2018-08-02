# Sample State

```js
{
  entities: {
    chats: {
      1: {
        id: 1,
        name: "Dumbledore's Army",
        is_group_chat: true
      },
      2: {
        id: 2,
        name: "Death Eaters",
        is_group_chat: true
      },
      3: {
        id: 3,
        name: "Private Chat",
        is_group_chat: false
      }
    },
    users: {
      1: {
        id: 1,
        first_name: "Harry",
        last_name: "Potter",
        birth_date: "07/31/1980"
        email: "harry@hogwarts.edu"
      },
      2: {
        id: 2,
        first_name: "Draco",
        last_name: "Malfoy",
        birth_date: "06/05/1990"
        email: "draco@hogwarts.edu"
      }
    },
    messages: {
      1: {
        id: 1,
        author_id: 1,
        chat_id: 1,
        body: "Snape is such a plebe. I'd duel him any day",
        created_at: '02/30/2018 10:30pm'
      },
      2: {
        id: 2,
        author_id: 2,
        chat_id: 2,
        body: "Guys, I'm kinda afraid to kill Dumbledore!!",
        created_at: '03/20/2018 12:30pm'
      },
      3: {
        id: 3,
        author_id: 1,
        chat_id: 3,
        body: "BRO, YOU CAN'T JUST CALL PEOPLE MUD-BLOODS!",
        created_at: '09/13/2018 12:30pm'
      },
    },
    chat_users: {
      1: {
        id: 1,
        user_id: 1,
        chat_id: 1,
        user_nickname: "The Boy Who Lived"
      },
      2: {
        id: 2,
        user_id: 2,
        chat_id: 2,
        user_nickname: "Elite Pureblooded Wizard"
      },
      3: {
        id: 3,
        user_id: 1,
        chat_id: 3,
        user_nickname: "Harry Potter"
      },
      4: {
        id: 4,
        user_id: 2,
        chat_id: 3,
        user_nickname: "Draco Malfoy"
      },
    }
  },
  ui: {
      loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    messageForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```