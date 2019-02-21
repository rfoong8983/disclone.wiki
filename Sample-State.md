```{
  entities: {
    servers: {
      1: {
        id: 1,
        owner_id: XXX,
        server_name: "Bungalow of Bloos",
        is_direct: false
      },
      2: {
        id: 2,
        owner_id: XXX,
        server_name: "direct_uid_4_7_21",
        is_direct: true
      },
      3: {
        id: 3,
        owner_id: XXX,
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
      }
    },
    users: {
      4: {
        id: 4,
        alias: ,
        username: ,
        pw_digest: ,
        server_id: ,
        curr_channel_id: ,
        curr_voice_id: ,
        session_token:
      },
      7: {
        id: 7,
        alias: ,
        username: ,
        pw_digest: ,
        server_id: ,
        curr_channel_id: ,
        curr_voice_id: ,
        session_token:
      },
      21: {
        id: 21,
        alias: ,
        username: ,
        pw_digest: ,
        server_id: ,
        curr_channel_id: ,
        curr_voice_id: ,
        session_token:
      }
    },
    messages: {
      1: {
        id: ,
        channel_id: ,
        author_id: ,
        body: ,
        type:
      },
      1: {
        id: ,
        channel_id: ,
        author_id: ,
        body: ,
        type:
      },
      1: {
        id: ,
        channel_id: ,
        author_id: ,
        body: ,
        type:
      }  
    },
    reactions: {
      1: {
        id: ,
        message_id: ,
        reactor_id: ,
        body: 
      },
      1: {
        id: ,
        message_id: ,
        reactor_id: ,
        body: 
      },
      1: {
        id: ,
        message_id: ,
        reactor_id: ,
        body: 
      }
    }
  },
  ui: {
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