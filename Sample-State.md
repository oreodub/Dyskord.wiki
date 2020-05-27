```
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "League of Legends in 30 minutes?",
        author_id: 17,
        channel_id: 1,
      },
      2: {
        id: 2,
        body: "Oh yes, catch you on the rift!",
        author_id: 77,
        channel_id: 1,
      },
    },

    channels: {
           1: {
             id: 1,
             name: "Gaming",
             server_id: 22
             message_ids: [1, 2]
           }, 
           2: {
             id: 2,
             name: "Chillax",
             server_id: 22
             message_ids: [3, 33, 333]
           },
       },

   servers: {
           22: {
              id: 22,
              name: "Cool Dudes",
              owner_id: 55
              channel_ids: [5, 10, 15]
           },
           44: {
              id: 44,
              name: "Pi Delta Psi",
              owner_id: 17
              channel_ids: [1, 2]
           },
       },

   server_users: {
           1: {
              id: 1,
              server_id: 44
              user_id: 17
           },
           2: {
              id: 2,
              server_id: 44
              user_id: 77
           },
       },

    users: {
      17: {
        id: 17,
        username: "oreodub"
      },
      77: {
        id: 77,
        username: "adreeyun",
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username/password"],
    messages: ["Cannot send blank messages"],
  },
  session: { current_user_id: 17 }
}

```