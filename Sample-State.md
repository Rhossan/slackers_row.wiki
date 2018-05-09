````js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'coach_potato',
        profile_pic: ifeje.jpg,
      },
      2: {
        id: 1,
        username: 'bri-bry',
        profile_pic: abffd.jpg,
      },
      3: {
        id: 1,
        username: 'football_head',
        profile_pic: fsads.jpg,
      }
    },
    Messages: {
      1: {
        channel_name: 2018-03-19,
        users_joined: {
          1: {user_id: 23},
          2: {user_id: 13},
          3: {user_id: 190}
        },
        posts {post_id: 1, post_id: 2},
      }
      2: {
        channel_name: general,
        users_joined: {
          1: {user_id: 23},
          2: {user_id: 13},
          3: {user_id: 190}
        },
        posts {post_id: 33, post_id: 34},
      }
    },
    posts: {
      1: {
        timestamp: feb. 23, 2018,
        user_id: 23,
        body: "free stoopkid!"
        reactions_to_post: {
          //can react to own post
          1: {reaction_id: 233, post_id: 23}
          2: {reaction_id: 223232, post_id: 13}
        }
      }
      2: {
        timestamp: feb. 23, 2018,
        user_id: 13,
        body: "football head..."
        reactions_to_post: {
          1: {reaction_id: 233, post_id: 190}
          2: {reaction_id: 23333, post_id: 13}
        }
      }
    }
    reactions {
      233: {id: 233, img: sdfjs.jpg, description: "slowparrot" }
      23333: {id: 23333, img: fdfsdff.jpg, description: "fire"  }
    }


  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    message_form: ["message cant be blank"],
  },
  session: { id: 57 }
}


````