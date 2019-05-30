# Requirements Analysis Document
The following is a list of user stories which have been elicited from the product owner and provide information as to what functionalities the application should offer. It also depicts which user stories were implemented in respective sprints as well as their subtasks.

## User Stories and Tasks Completed In Sprint 1 
1. As a user, I want to be able to log into the app using my credentials, in order to gain access to the features of the app.\
**Completed Tasks:** 
   - Create the login page User Interface (i.e design the layout)  
   - Customise the User Interface (e.g Password should show bullets)
   - Link the database with the Login Page  
   - Add Email verification
   - User Input Validation
       
2. As a user, I want to be able to register on the app so that I can have a profile on the app which allows me access to app features.\
**Completed Tasks:** 
   - Create a Register Page UI with labels,input text and buttons 
   - Link the database with the Registration Page
   - Validation of user input from register page

3. As a user I want to be able to log into the app using only my email address and password as it is easier to remember and more convenient. I would like to do this in order to gain access to the features of the application.\
**Completed Tasks:** 
   - Customise login acceptance criteria
   - Allow registrations using email and password only

* General Application Setup Tasks
   - Create the database 
   - Create mock News Feed User Interface 
   - Test Github and Taiga Integration


## User Stories and Tasks Completed In Sprint 2
1. As a user I would like to view the news feed so that I can select articles I want to read.\
**Completed Tasks:** 
   - Create User Interface for NewsFeed Page
   - Fetch an article from the vuvuzela website 
   - Create article class 
   - Handle Back end for Newsfeed
   - Send Article to Firebase Database
   - Retrieve Article From Firebase Database


2. As a user I would like to add a comment so that I can share my views with other users.\
**Completed Tasks:** 
   - Create the UI for the comment section 
   - Link the comment to the article 
   - Display the Comment under the comment section
   - Add the article to the database 
   - Get comments from the database

3. As a user, I want to be able to rate articles by liking and disliking them in order to give feedback on the article.\
**Completed Tasks:** 
   - Create like and dislike buttons
   - Update the database after the like or dislike button has been clicked
   - Get article ratings from the database
   - Customize the like and dislike buttons

## User Stories and Tasks Completed In Sprint 3
1. As a user, I want to comment on other users comments so that I may share my views on what was said in that particular comment.\
**Completed Tasks:** 
   - Create updated User Interface for displaying multiple comments
   - Send comments to database with related comments ID
   - Retrieve comments from database with related comments ID

2. As a user, I want to like or dislike a comment so that I can show if I agree or disagree with that particular comment.\
**Completed Tasks:** 
   - Create a default listview layout for comments
   - Add like and dislike buttons to comment layout.
   - Implement logic behind like and dislike buttons
   - Store comments with number of likes in database
   - Retrieve comments and likes from database

## User Stories and Tasks Completed In Sprint 4
1. As a user, I want to see article comments and replies in hierarchical form so that I may view all the replies and comments at once.\
**Completed Tasks:** 
   - Create updated User Interface for displaying multiple comments in hierarchical form
   
2. As a user, I want to receive a notification once someone has liked my comment so that I may know whether my opinion is well received\
**Completed Tasks:** 
   - Setup Firebase Cloud Messaging
   - Create Cloud Function for Database
   - Create Server Side Function for Like push notifications
   - Customise Notifications Layout
   - Retrieve and Display Like Notification Data from database

3. As a user, I want to be able to sort comments and replies by number of likes so that I may view replies by the order of likes.\
**Completed Tasks:** 
   - create sort by like button
   - create sort by like function

4. As a user, I want to see a limited number of replies and have an option to see more so that I do not have to scroll through all the replies to see the other comments.\
**Completed Tasks:** 
   - create a function to display limited number of replies
   - create a button/link to view more replies

5. As a user, I want to sort the replies by how recent they are so that I can see the latest replies first.\
**Completed Tasks:** 
   - create sort by recent button
   - create sort by recent function

6. As a user, I want to receive a notification once someone has replied to my comment so that I may be aware of a response to my opinion.\
**Completed Tasks:** 
   - Create Notifications UI
   - Customize Notifications UI
   - Backend for Notifications Activity
   - Server Side for comments push notifications
   - Create Notifications Activity Instrumentation Test
   - Create Notification Class
   - Retrieve and Display Notification data from database

