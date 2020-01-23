```js
{
  entities: {
    boards: {
      1: {
        id: 1,
        creator_id: 10,
        title: 'board 1',
        description: '',
        member_ids: [10, 20],
        archived: false
      }
    },
    lists: {
      1: {
        id: 1,
        board_id: 1,
        title: "list 1 in board 1",
        archived: false
      },
      2: {
        id: 2,
        board_id: 1,
        title: "list 2 in board 1",
        archived: false,
      }
    },
    cards: {
      1: {
        id: 1,
        list_id: 1,
        title: "card 1",
        archived: false,
        description: "card 1 in list 1 of board 1",
        due_date: "January 23, 2020",
      },
      2: {
        id: 2,
        list_id: 1,
        title: "card 2",
        archived: false,
        description: "",
        due_date: "",
      },
      3: {
        id: 3,
        list_id: 2,
        title: "card 3",
        archived: false,
        description: "card 3 in list 2",
        due_date: "",
      },
      4: {
        id: 4,
        list_id: 2,
        title: "card 4",
        archived: true,
        description: "card 4 in list 2",
        due_date: "January 20, 2020",
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 10,
        card_id: 1,
        body: "1st comment on card 1"
      },
      2: {
        id: 2,
        author_id: 20,
        card_id: 1,
        body: "2nd comment on card 2"
      },
    },
    users: {
      10: {
        id: 10,
        email: "user1@example.com",
        username: "user1",
        board_ids: [1],
        comment_ids: [1],
      },
      20: {
        id: 20,
        email: "user2@example.com",
        username: "user2",
        board_ids: [1],
        comment_ids: [2],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [],
    board: [],
  },
  session: { current_user_id: 2 }
}
```