```{
  entities: {
    servers: {
      1: {
        id: 1,
        ownerId: null,
        serverName: "@me"
      },
      2: {
        id: 2,
        ownerId: 21,
        serverName: "Bungalow of Bloos"
      },
      3: {
        id: 3,
        ownerId: 4,
        serverName: "Noisy Meditation"
      }
    },
    channels: {
      8: {
        id: 8,
        serverId: 1,
        channelName: "#The Train Station"
      },
      13: {
        id: 13,
        serverId: 3,
        channelName: "#General"
      },
      14: {
        id: 14,
        serverId: 1,
        channelName: "#Hyperbolic Time Chamber"
      },
      15: {
        id: 15,
        serverId: 2,
        channelName: "#General"
      }
    },
    users: {
      4: {
        id: 4,
        email: "bakhlava@gmail.com",
        username: "Ryn"
      },
      7: {
        id: 7,
        email: "freelancer@gmail.com",
        username: "Freelancer"
      },
      21: {
        id: 21,
        email: "zotkyle@gmail.com",
        username: "ZOTKYLE"
      }
    },
    messages: {
      1: {
        id: 1,
        channelId: 13,
        authorId: 4,
        body: "hey anyone playing anything?"
      },
      2: {
        id: 2,
        channelId: 13,
        authorId: 21,
        body: "we're doing some comp"
      },
      3: {
        id: 3,
        channelId: 13,
        authorId: 7,
        body: "check out the patch notes https://playoverwatch.com/en-us/news/patch-notes/pc/#patch-54983"
      }
    }
  },
  ui: {
    modalActive: true/false,
    loadingActive: true/false,
    currentServerId: 1,
    currentChannelId: 14
  },
  errors: {
    login: ["Incorrect email/password combination", "email is already taken"],
    serverCreateModal: ["Server name cannot be blank", "Server name already exists"],
    joinServerModal: ["Server link cannot be blank"],
    createTextChannelModal: ["Channel name cannot be blank", "Channel name already exists"]
  },
  session: { currentUserId: 4 }
}
```