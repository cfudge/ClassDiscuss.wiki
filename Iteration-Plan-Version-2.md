# Iterative Planning for sprint 1 
Sprint 1
1.As a user, I want to be able to log in to the app using my University of Alberta email address and my password.  8 point  (Valerie)
Acceptance Criteria: There is a nice log-in screen, and only users with the University of Alberta email address can log in. There will be an option to log-in with gmail. 
Tasks:
1.Investigate the University of Alberta’s Identity Management Services(IMS) and the google API
2.Use whichever API is more appropriate(whichever one the client wants to use) to implement a log in 3.function in the app using a university of alberta gmail account or ccid(depending on which API is used) by creating the log-in screen displaying and the Nim image. (see log in screen mockup)

2. As a user, I want to be able to view a list of all channels that I can subscribe to.. 3 points (Cole)
Acceptance Criteria: For now, just have a hardcoded list of channels that are clickable, but clicking them will do nothing for now.
Tasks:
1.Create an activity that displays a listview of channels, which are hardcoded in for now.
2.Make this activity accessible by pressing the add button on the my channels screen.

3. As a user, I want to add/remove channels from my channels screen. 8 points (Nancy)
Acceptance Criteria: 
My-Channels screen:
• users can add/remove channels from the my channels (up to 5). (Nancy)
Tasks:
1.Create a new screen for “my-channels”
2. In the listview of channels mentioned in user story 2, it should be possible to add the channel to the my channels screen(i.e. subscribe to it) by some mechanism(e.g. by pressing a button in the listview element or by tapping the element)
3.In the my channels screen, tapping the edit button should allow the user to select channels to be deleted.

4. As a user, I want to be able to change my default username (which is their ccid) from my profile page. 8 points (Nhu)
Acceptance Criteria: There is a user creation screen. users can fill in their information, save it, and are able to edit their information. For now, the only information needed is the username, the user’s email address(with a check box for privacy or public), 
Tasks:
1. Create an activity that allows the user to see their username, profile picture and email address. The username is editable.
2. Make this activity accessible from other activities(e.g. through the menu button)

5. As a user, I want to activate and deactivate channels on my channels screen so that I only receive notifications from active channels. 3 points (Kelsey) 
 Acceptance Criteria: The icons appear on the channels, and when clicked on, change the icon to either active or non-active. A user can only be active on the channels when they are located on campus.
Tasks:
1.Make it possible to toggle any activity on the my channels page between active and inactive through some mechanism(e.g. by tapping and holding on the channel)


# Requirement Updates

* Users are able to “activate/deactivate” channels to start/stop receiving notifications from them
* Users are able to receive requests from other users
* Users are able to accept requests from other users
* Management requests/ feedback addressed
* The TA wanted us to have a more detailed meeting minutes

# Management requests/ feedback addressed
* The TA wanted us to have a more detailed meeting minutes


