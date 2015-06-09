1. sign up
  - facebook
2. register phone number
  - verify phone number by sending message to client and confirming that
3. update profile and user name
4. initialze
  - synchronize contact
    - delete all contacts in parse and upload local contacts to parse server
  - find new friend
    - synchronize contacts with friends in parse server and save new friends in parse
    - client get new friends from parse and pin all of that
  - get existing friends
    - get all existing friends from parse server and pin all of that (save to local store)
  - complete siging up process ( the "completed" attribute of user class will be "true")