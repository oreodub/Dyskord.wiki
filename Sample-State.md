```
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "League of Legends in 30 minutes?",
        authorId: 17,
        channelId: 1,
      },
      2: {
        id: 2,
        body: "Oh yes, catch you on the rift!",
        authorId: 77,
        channelId: 1,
      },
    },

    channels: {
           1: {
             id: 1,
             name: "Gaming",
             serverId: 22
             messageIds: [1, 2]
           }, 
           2: {
             id: 2,
             name: "Chillax",
             serverId: 22
             messageIds: [3, 33, 333]
           },
       },

   servers: {
           22: {
              id: 22,
              private: false,
              name: "Cool Dudes",
              ownerId: 55,
              channelIds: [5, 10, 15],
              userIds: [6, 11, 16, 77]
           },
           44: {
              id: 44,
              private: false,
              name: "Pi Delta Psi",
              ownerIds: 17,
              channelIds: [1, 2],
              userIds: [11, 16, 25, 26, 34]
           },
       },

    users: {
      17: {
        id: 17,
        username: "oreodub",
        serverIds: [23, 47, 82],
        ownedServerIds: [17]
      },
      77: {
        id: 77,
        username: "adreeyun",
        serverIds: [22],
        ownedServerIds: []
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