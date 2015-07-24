1. sign up    **_`implemented`_**
  - facebook

2. register phone number    **_`implemented`_**
  - verify phone number by sending message to client and confirming that

### 3. **update profile and user name     _`implementing`_**  <br />
`changing profile picture doesn't work`

4. initialize   **_`implemented`_**  
  - if there is other users having current user's phone number in Contact, add current user to their friend list
  - synchronize contact
    - delete all contacts in parse and upload local contacts to Parse server
  - find friends with contact
    - find friends and add to Friend class in Parse server
  - get existing friends
    - get all existing friends from Parse server and pin all of that (save to local store)
  - complete signing up process ( the "completed" field of user class will be "true")