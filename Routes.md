routes :
  frontend
    /splashscreen
      /login https://slack.com/signin
        (first route has workspace input) 2nd has https://app-academy.slack.com/ (workspace name in front of query string)
      /signup
        https://app-academy.slack.com/signup (has string of workspace still)
        also will have to handle if person is not part of any workspaces, what to do?
          maybe ask them to join first and then ask if they would like to join public channels or create their own
      /mainpage (messages/general)
        https://app-academy.slack.com/messages/C03GU502Q/, signing in, immediately goes to the general channel, of the workspace
      /proile and account -
        adds the profile stuff to the right of the messages you are already on, like so https://app-academy.slack.com/messages/D9QS7CHHS/team/U9QS7CD36/ where team starts, and from now on going to any page will have that part of the query string like so, https://app-academy.slack.com/messages/C9QSLCQDT/team/U9QS7CD36/
        preferences, just creates a popup with information
        /messages will be in general automatically





Notes: figure out how to query to the front of the url,
all messages area are nothing more than messages, https://app-academy.slack.com/messages/DAE1UGXUK/ direct and here https://app-academy.slack.com/messages/C03GU502Q/ general

API endpoints -
  users
    GET api/users return user info
    POST api/users - sign up
    session login and logout
  Messages instead of channels
    GET api/messages receive all messages
    GET api/messages/:id receive message
    POST api/messages create message
    Patch, api/messages/:id adding things to messages necessary?
    delete api/messages//:id messages if you are owner
  Posts
    GET api/posts - get all posts that match message id (join table)
    POST api/posts - create a new post in message
    delete api/posts/:id delete a post
    PATCH api/posts/:id edit a post
  Reactions
    GET api/reactions get all reactions
    GET api/reactions/:id get reaction by id (if user types in reaction name :fire)
  session
    usual sign in sign out



Notes: channel and D.M are types, threads could be at very end..
