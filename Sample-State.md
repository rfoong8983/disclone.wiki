```{
  entities: {
    servers: {
      1: {
        id: 1,
        owner_id: 21,
        server_name: "Bungalow of Bloos",
        is_direct: false
      },
      2: {
        id: 2,
        owner_id: 7,
        server_name: "direct_uid_4_7_21",
        is_direct: true
      },
      3: {
        id: 3,
        owner_id: 4,
        server_name: "Noisy Meditation",
        is_direct: false
      }
    },
    channels: {
      8: {
        id: 8,
        server_id: 1,
        channel_name: "The Train Station",
        is_text?: false
      },
      13: {
        id: 13,
        server_id: 3,
        channel_name: "#General",
        is_text?: true
      },
      14: {
        id: 14,
        server_id: 1,
        channel_name: "Hyperbolic Time Chamber",
        is_text?: false
      },
      15: {
        id: 15,
        server_id: 2,
        channel_name: "#General",
        is_text?: true
      }
    },
    users: {
      4: {
        id: 4,
        alias: "Ryn",
        username: "bakhlava",
        curr_server_id: 1,
        curr_text_id: 13,
        curr_voice_id: 14
      },
      7: {
        id: 7,
        alias: "Freelancer",
        username: "Freelancer",
        curr_server_id: 1,
        curr_text_id: 13,
        curr_voice_id: 14
      },
      21: {
        id: 21,
        alias: "ZOTKYLE",
        username: "ZOTKYLE",
        curr_server_id: 1,
        curr_text_id: 13,
        curr_voice_id: 14
      }
    },
    messages: {
      1: {
        id: 1,
        channel_id: 13,
        author_id: 4,
        body: "hey anyone playing anything?",
        type: "text"
      },
      2: {
        id: 2,
        channel_id: 13,
        author_id: 21,
        body: "we're doing some comp",
        type: "text"
      },
      3: {
        id: 3,
        channel_id: 13,
        author_id: 7,
        body: "check out the patch notes https://playoverwatch.com/en-us/news/patch-notes/pc/#patch-54983",
        type: "text"
      }
    },
    reactions: {
      1: {
        id: 1,
        message_id: 2,
        reactor_id: 4,
        body: "U+1F44D"
      },
      2: {
        id: 2,
        message_id: 3,
        reactor_id: 4,
        body: "U+1F44D"
      }
    }
  },
  ui: {
    modalActive: true/false,
    loadingActive: true/false
  },
  errors: {
    login: ["Incorrect username/password combination", "Username is already taken"],
    serverCreateModal: ["Server name cannot be blank"],
    joinServerModal: ["Server link cannot be blank"],
    createTextChannelModal: ["Channel name cannot be blank", "Channel name already exists"],
    createVoiceChannelModal: ["Channel name cannot be blank", "Channel name already exists"]
  },
  session: { currentUserId: 4 }
}
```