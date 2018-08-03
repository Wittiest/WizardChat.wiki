# Sample State

```js
{
  entities: {
    chats: {
      1: {
        id: 1,
        name: "Dumbledore's Army",
        isGroupChat: true
      },
      2: {
        id: 2,
        name: "Death Eaters",
        isGroupChat: true
      },
      3: {
        id: 3,
        name: "Private Chat",
        isGroupChat: false
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Harry",
        lastName: "Potter",
        birthDate: "07/31/1980"
        email: "harry@hogwarts.edu"
      },
      2: {
        id: 2,
        firstName: "Draco",
        lastName: "Malfoy",
        birthDate: "06/05/1990"
        email: "draco@hogwarts.edu"
      }
    },
    messages: {
      1: {
        id: 1,
        authorId: 1,
        chatId: 1,
        body: "Snape is such a plebe. I'd duel him any day",
        createdAt: '02/30/2018 10:30pm'
      },
      2: {
        id: 2,
        authorId: 2,
        chatId: 2,
        body: "Guys, I'm kinda afraid to kill Dumbledore!!",
        createdAt: '03/20/2018 12:30pm'
      },
      3: {
        id: 3,
        authorId: 1,
        chatId: 3,
        body: "BRO, YOU CAN'T JUST CALL PEOPLE MUD-BLOODS!",
        createdAt: '09/13/2018 12:30pm'
      },
    },
    chatUsers: {
      1: {
        id: 1,
        userId: 1,
        chatId: 1,
        userNickname: "The Boy Who Lived"
      },
      2: {
        id: 2,
        userId: 2,
        chatId: 2,
        userNickname: "Elite Pureblooded Wizard"
      },
      3: {
        id: 3,
        userId: 1,
        chatId: 3,
        userNickname: "Harry Potter"
      },
      4: {
        id: 4,
        userId: 2,
        chatId: 3,
        userNickname: "Draco Malfoy"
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