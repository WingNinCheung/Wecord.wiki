# User Stories

## Users

### Splash Page
- As a site visitor or a registered user, I want to land on an exciting splash page that shows me exactly what the site is about, and has clear buttons that I can follow to log in or sign up
  - So that I can understand the site's purpose
  - So that I can easily make an account if I want to 
  - So that I can sign in
- As a registered user, I want to see what is new on the site and easily find a log in button
  - So that I can log in 

**Acceptance Criteria**
* Page should be exciting enough to make someone want to use it
* Page should clearly show the purpose of the site
* Log in and signup buttons should be easily accessible

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the /signup page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I should be able to upload a picture (for now a URL) for my account 
    - I would like the website to log me in upon successful completion of the sign-up form
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should match the overall design of the site 
* Upon successful account creation, user should be redirected to their "home" view (like a view of their private messages)
* When failing to register, the form should be repopulated with user's prior input
* Error messages should also be displayed with failed registration

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a login form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the login form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

**Acceptance Criteria**
* Form should be a similar style to the signup form  
* Upon successful login, user should be redirected to home page
* When login fails, the form should be repopulated with user's valid prior input except for password
* An error message should display when login fails

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

**Acceptance Criteria**
* On login & signup pages, have a "Demo User" button to use site as a normal user
* Should follow same route as login and signup

### Log Out
- As a logged in user, I want the log out button to be in an intuitive place
  - While on any page of the site:
    - I can log out of my account and be redirected to a login page.

**Acceptance Criteria**
* Logout button should be in the gear dropdown (on discord it's on the bottom left and drops "up")
* Upon logout, redirect to splash page

## Servers

### Create a Server
- As an authorized user, I want to be able to create a server that aligns with my interests
- Should be intuitive and easy to do 

**Acceptance Criteria**
* Like on Discord, we should have a "+" button in a list of servers with an overlay text that explains what it is for
* Clicking that button will open a form for a new server (Note: Discord has templates but we don't have to do that. also modal would be ideal here) 

### View a Server
- As an authorized user, I want to be able to browse the servers I have joined, and view all of the channels and messages inside
- The servers should be easy to find 
- When clicking on a server photo, I am taken to the server's page

**Acceptance Criteria**
* Servers should be in a scrolldown list with photos
* Clicking on a server in the list should take the user to the server's main page (general channel) 

### Edit a Server
- As an authorized user and admin of the particular server, I want to be able to edit my server's details (can change name, members)

**Acceptance Criteria**
* Should be able to change things like- members, server name, create channel, delete server
* This info should be in a dropdown from the server name

### Delete a Server
- As an authorized user and admin of a particular server, I want to be able to delete my server.
  - Perhaps I made it by accident, or nobody is really active it in anymore
- As someone who does not want to delete their server, I would like a confirmation to make sure I do not delete my server by accident

**Acceptance Criteria**
* Should have this option in the server dropdown
* There should be a confirmation box to stop someone from accidentally deleting it

## Channels

### View Channels
- As an authorized user and member of a server, I want to be able to view all channels in that server
  - So I can access conversions between members of that server
- I would like the channels to have categorical names so that I know what kind of topics I can discuss there 

**Acceptance Criteria**
* Channels should have titles that describe their theme
* Any user who is logged in and a member of the server should be able to view them 
* BONUS: Channels have categories and can be organized in them, categories can be a drop down that gets hidden when clicked

### Create a Channel
- As an admin or master admin of a server, I want to be able to create new channels and name them
  - So I can organize my server and organize our conversations 

**Acceptance Criteria**
* Clicking the server title should make a dropdown list that has the options to create a new channel
* Either: make a modal with a form for the channel name, or render a text input box in the channels column where the user can input the channel name 

### Edit a Channel
- As an admin or master admin of a server, I want to be able to edit the names of channels
  - for whatever reason

**Acceptance Criteria**
* Should be able to right-click the channel name OR there should be a "gear" button to click and with the options to edit and delete the channel
* Editing the channel name should make the text box reappear where you can edit the name 

### Delete a Channel 
- As an admin or master admin of a server, I want to be able to delete channels 
  - for whatever reason

**Acceptance Criteria**
* Should be able to right-click the channel name OR there should be a "gear" button to click and with the options to edit and delete the channel
* Upon deletion, the channel name should disappear from the column of channels 

## Private Messages (conversations)

### Send (create) a message
- As an authorized user, I want to be able to message others privately and directly
- I want to be able to press enter to send a message, or click an arrow button to submit 
- I should be able to select my friend from a list, or search my friend list to find them
- Ideally I can send messages, gifs, and pictures

**Acceptance Criteria**
- The textarea box should start off as one line but then dynamically expand with the length of the user's message
- The sent message should update in real time on the page
- Ideally, if the text is a URL then it should render on the page as an image

### Read messages
- As an authorized user and as a participant of a conversation, I want to be able to read all of the messages between me and specific people
- I do not want anyone who is not in the chat to be able to see these conversations 

**Acceptance Criteria**
* Messages should load in real time on the page, loading at the bottom 
* Clicking on a user in the side bar should load the conversations with our user and that particular user
* Should show the time on the top of the message, also the day (with "Today" for today, "Yesterday", then actual weekday (Thursday, Friday), then finally the dates if it's been over a week

### Edit a message
- As an authorized user and owner of a message, I sometimes want to edit my messages if I had a typo or said something I regret.

**Acceptance Criteria**
* Authorized user and owner of their message should be able select a dropdown via a button "..." that has the options to edit or delete a message

### Delete a message
- - As an admin of a server, I would like to be able to delete a user's message if it is inappropriate
- As an authorized user and server member, I would like to be able to delete my own message. 

**Acceptance Criteria**
* User should be able select a dropdown via a button "..." that has the options to edit or delete a message


