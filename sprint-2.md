6. As a user, I want to be able to search a list of all channels available for subscription using a search bar. Exact or closely matched channels will appear at the top of the list(if any exist, i.e a fuzzy search). 1 point
acceptance Criteria: There is a list of channels, and when the user inputs the name of a channel in the search box, the channels will display at the top (kelsey)

Tasks:

In the activity from user story 2, there should be a search bar above the listview of channels. When the user types in the search bar, the channels in the list will be sorted based on the input.

7. As a user, I want to be able to make posts in a channel that I am subscribed to. 5 points (nancy)

	acceptance Criteria: a user can send a message in the chat channel and the respective channel will see it. For this story, we do not need to have the message pushed to server yet., since there is another User Story for pushing: “ As a user, my messages posted in a channel will be pushed to a server and be viewable to others subscribed to the same channel. “ 

Tasks

A text box will be added to the bottom of the activity that displays the chat. New posts will be typed in that box.
A post button will be added beside it.

Pressing post must create an object that describes the new post

Code must be added that adds the new post to the list of posts associated with the channel the post is made in.
Code/xml files must be added to make the list of posts associated with the channel appear in a listview in the chat under that channel. 

This could require a custom arrayadapter to be developed



8. As a user, my messages posted in a channel will be pushed to a server and be viewable to others subscribed to the same channel. 10 points (nhu)

	acceptance Criteria: Backend code has to be created. Messages will be pushed to google engine, and other apps can pull the messages and display it on respective channel screen. 

Tasks:

The google engine needs to be researched to a greater extent
If there is any code that needs to be added to the project in order to use the google engine, then it needs to be added to the project.

An account needs to be created for us to use to store data using google engine.

Code must be added to push local additions to the channel’s list of posts to the google engine database.

Code must be added that causes any user’s app to pull any new posts from the database from any channels that they are subscribed to periodically

If there are any resulting race conditions, they will need to be dealt with.

Write code to push the new profile information to the server, overwriting any existing information associated with the same ccid. 



9. As a user, I want to be able to view other user’s profile details such as their profile image and username by clicking on their username.  Their email address will also be displayed if they change their username to something other than their ccid. 1 point

	acceptance Criteria: Clicking on the user’s username will display a new screen that contains all of their user profile information.

Tasks: 

An activity that displays this information must be created. 
This activity must be made accessible from any chat by tapping on the username associated with the post.
The activity needs to be able to pull all of the information related to the user from the database on google engine.