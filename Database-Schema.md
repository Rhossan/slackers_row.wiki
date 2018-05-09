.user:
  id integer - not null, primary key
  username string - not null, indexed, unique
  email string - not null, indexed, unique
  pw_digest string - not null
  session_token string - not null, indexed, unique

Messages
  type: string - not null choose bw channel, DM, and thread for later
  post_id: integer - not null, indexed, unique
  owner_id - can delete Messages channel?
  users_joined - join table of all user_ids that have this message id?

posts
  message_id integer - not null, foreign key
  id integer - not null, primary key
  body text - not null,
  created_at datetime null false

reactions
 