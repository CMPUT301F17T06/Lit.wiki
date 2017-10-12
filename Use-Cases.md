# 01.01.01
**Use case Name:** AddHabit

**Goal:** add habit event to user’s habit list

**Trigger:** User chooses the add habit option

**Precondition:** N/A

**Postcondition:** On success, a new habit is added to the user’s habit list, and updated

**Basic flow:**

 * User click on add habit option

 * User type in habit name

 * User enters detail info of the habit (optional)

 * User chooses to save the habit event and the system adds the habit event to the habit list

**Alternative flow:**

 * The user may choose to cancel

 * The system does not save the habit and goes back to the previous view

 * The habit has already exist, show error message

# 01.02.01

**Use case Name:** SetHabitFrequency

**Goal:** set frequency(times per week) for a habit

**Trigger:** user select a habit

**Precondition:** the habit exists, user is the owner of that habit

**Postcondition:** on success, frequency of the habit is set and updated

**Basic flow:**

 * User selects a habit

 * User enters the detail view of the selected habit

 * User set habit frequency

 * User chooses to save the frequency set

**Alternative flow:**

 * User may choose to cancel change

# 01.03.01

**Use case Name:** ViewHabitDetail

**Goal:** show detail page of a habit

**Trigger:** user click on a habit

**Precondition:** the habit exist

**Postcondition:** on success, bring user to the corresponding habit detail view

**Basic flow:**

 * User clicks on habit

 * User enters the detail view of that habit

 * User may choose to quit

 * User goes back to previous view

**Alternative flow:** 

 * User may allowed to edit detail

 * User chooses to save changes

# 01.04.01

**Use case Name:** EditHabitdetail

**Goal:** Edit detail of a habit

**Trigger:** User choose to edit detail when in the detail view of that habit

**Precondition:** habit exist, user must be the owner of that habit

**Postcondition:** on success, the detail is modified and saved and updated

**Basic flow:**

 * User click on that habit

 * User enters detail view of that habit

 * User may choose to modify detail of that habit

 * User may choose to save the changes

 * System goes back to habit detail view

**Alternative flow:** 

 * User may choose to cancel

 * System does not update changes

 * User may choose to go back to habit detail view

# 01.05.01

**Use case Name:** DeleteHabit

**Goal:** user deletes a habit of theirs from their own habit list

**Trigger:** user selects the delete event option when in habit detail view

**Precondition:** habit must exist and user must be the owner of that habit

**Postcondition:** on success, the habit event is removed from the user’s habit list

**Basic flow:**

 * On the habit detail view, the user chooses the delete option

 * System removes the habit event from the user’s habit list

 * Habit list is updated

**Alternative flow:** 

* N/A

# 01.06.01

**Use case Name:** SetHabitInfoLength

**Goal:** user set the habit title no more than 20 characters and habit reason to be no more than 30 characters

**Trigger:** user choose the “Set Format” option in habit detail view

**Precondition:** the habit must exist and user must be the owner of that habit

**Postcondition:** on success, the habit title is set to be no more than 20 characters and habit reason is no more than 30 characters

**Basic flow:**

 * User choose the “Set format” option in habit detail view

 * The habit title is set to be no more than 20 characters and habit reason no more than 30 characters

**Alternative flow:**

* N/A

# 01.07.01

**Use case Name:** SeeTodayHabit

**Goal:** show user’s today’s habits

**Trigger:** user choose “show my today habit” option

**Precondition:** N/A

**Postcondition:** user’s today’s habit is exhibited on view

**Basic flow:**

 * User choose “show my today’s habit” option

 * Any habit that scheduled to day in his habit list is shown

**Alternative flow:** 

* If the user does not have any habit, display a message

# 01.08.01

**Use case Name:** ShowHabitStatus

**Goal:** Display visual and statistical indicator showing user’s following status for each habit

**Trigger:** User choose the “show status” option

**Precondition:** N/A

**Postcondition:** Visual and statistical indicator showing user’s following statu for each habit

**Basic flow:**

 * User chooses the “show status” option

 * Visual and statistical indicator showing user’s following status for each habit is displayed

**Alternative flow:** 

* If there is no habit exist, show a message

# 03.01.01

**Use case Name:** UniqueIdentifier

**Goal:** Uniquely identify each user

**Trigger:** N/A

**Precondition:** N/A

**Postcondition:** N/A

**Basic flow:**

 * Assign a unique ID to each user when register

**Alternative flow:** 

 * N/A

# 04.01.01

**User Needs:** As a participant, I want to view as a list my habit history, sorted in reverse chronological order (most recent coming first).

**Use Case Name:** ViewHabitHistory

**Goal:** view the users habit history

**Trigger:** user selects view habit history

**Precondition:** user must be the owner of habit history

**Postcondition:** On success, a list of the user habit events are displayed, sorted from most recent to least recent

**Basic Flow:**

 * User selects view habit history 

 * System lists habit events in reverse chronological order

**Alternate Flow:**

 * User may edit or delete habit event
 
 * System updates habit history

**Exception:** If system doesn’t find any habit events for the user

 * System displays a message notifying user that there are no habit events to display

# 04.02.01

**User Needs:** As a participant, I want to filter my habit history list to show only a particular type of habit.

**Use Case Name:** FilterHabitHistoryType

**Goal:** view the habit history of particular habits

**Trigger:** user selects add habit type filter

**Precondition:** user must be the owner of habit history

**Postcondition:** On success, a list of the user habit events that are specific to a type of habit are displayed

**Basic Flow:**

 * User selects add habit type filter 

 * System lists habit types and prompts user to select 

 * User selects habit types

 * System prompts user to confirm or cancel

 * User selects confirm

 * System displays a list of habit events that are of the selected types 

**Alternate Flow:**

 * User selects cancel

 * System returns to previous view

**Exception:**If system doesn’t find any habit events of the selected habit types

 * System displays a message notifying user that there are no habit events to display

# 04.03.01

**User Needs:** As a participant, I want to filter my habit history list to show only habit events whose comment text contains a given word.

**Use Case Name:** FilterHabitHistoryComment

**Goal:** view the habit history with certain comments

**Trigger:** user selects add habit comment filter

**Precondition:** user must be the owner of habit history

**Postcondition:** On success, a list of the user habit events that have a specific text in the comment are displayed

**Basic Flow:**

* User selects add comment filter 

* System prompts user to input text

* User inputs text

* System prompts user to confirm or cancel

* User selects confirm

* System displays a list of habit events that have the given text in the comments

**Alternate Flow:**

* User selects cancel

* System returns to previous view

**Exception:**If system doesn’t find any habit events that have the specific text in the comment 

* System displays a message notifying user that there are no habit events to display



# 05.01.01
**Use Case Name:** SendFollowRequest  

**Goal:** Request to follow the statuses of another user’s all habits’ most recent event  

**Trigger:** User selects “request to follow” option on another user’s account  

**Precondition:** User knows username of user to follow   

**Postcondition:** Follow request sent from one user to another  

**Basic Flow:**  

 * User selects the search option  

 * Prompted to enter username or keyword to use to search users  

 * User enters username or keyword  

 * System displays list of matching users 

 * User selects "request follow" option 

 * System sends follow request, "request sent" notification displayed  


# 05.02.01
**Use Case Name:** ConfirmFollowRequest  

**Goal:** User confirms request from another user to follow the statuses of all his habits’ most recent event  

**Trigger:** User selects Confirm option on the request  

**Precondition:** Another user has sent a request to follow the user  

**Postcondition:** Requesting user is allowed to follow user's all habits’ most recent event  

**Basic Flow:**  

* User navigates to "follow requests"  

* System displays active follow requests with usernames of requesters and confirm or deny options  

* User selects confirm option  

* Request is removed from list of active follow requests, habits are now available to following user  

**Alternate Flow:**  

* User selects deny option  

* Request is removed from list of active follow requests, habits are not made available to following user  

# 05.03.01
**Use Case Name:** ShowFollowingStatues  

**Goal:** Display list of all following participant’s habits statues ordered by participant’s identifier and habit title  

**Trigger:** User navigates to "followed user Statues"  

**Precondition:** User has an account  

**Postcondition:** Habit’s statues from followed users are displayed in correct order  

**Basic Flow:**  

* User navigates to "following Statues"  

* System displays a list of Display list of all following participant’s habits statues ordered by participant’s identifier and habit title  

**Exception:** User has not followed any other users  

* Empty list is displayed  

# 06.01.01
**Use Case Name:** AttachLocation  

**Goal:** User can choose to add his current location attach to the habit event   

**Trigger:** User selects to enter his current location in the attach location option  

**Precondition:** User know his location  

**Postcondition:** On success, user's habit event with current location as well as other details are displayed  

**Basic Flow:**  

* User select the habit event detail option  

* System show the habit event detail and options  

* User selected attach location option  

* System prompted to enter location  

* User enter the location and select confirm  

* System display the habit event with current location  

# 06.02.01
**Use Case Name:** FilterHabitMap  

**Goal:** User can choose to view a map from filtered habit history list that contains and display all habit events in the list with their location   

**Trigger:** User selects the view map option in the filter option  

**Precondition:** User has non-empty filtered habit history list, and some habit in the list have the attached location  

**Postcondition:** On success, a map that contains and display all habit events with their location  

**Basic Flow:**

* User navigate to filtered habit history list  

* System display the filtered habit history list  

* User select the view map option   

* System display the map with habits event location  

**Exception:** If user's filtered habit history list is empty or no habit has location  

* Show a message that tells the user no result is found  

# 06.03.01
**Use Case Name:** FollowingHabitMap  

**Goal:** User can choose to view a map that contains and display all other users' recent habit event with their location in his following list  

**Trigger:** User selects the view map option in the filter option  

**Precondition:** User has a non-empty following list, and some habits in the following list has location  

**Postcondition:** On success, a map that contains and display all other users' recent habit event with their location will show up  

**Basic Flow:**  

* User navigate to Following list  

* System display the Following list  

* User select the view map option   

* System display the map with habits event location  

**Exception:** If user's filtered habit history list is empty or no habit has location  

* Show a message that tells the user no result is found  

# 06.04.01
**Use Case Name:** HabitMapDistance  

**Goal:** An expansion of the FollowingHabitMap use case  

* Now the map display the user habits or following users that have locations within 5km of the user's current location  

**Trigger:** User selects the view map option with distance, and select user’s habits or following users’ habit   

**Precondition:** User has a non-empty following list, and some habits in the following list or user’s habits list has location  

**Postcondition:** On success, a map that contains and display user’s habits event within 5km of user's current location  

**Basic Flow:** 

* User navigate to Following list or user’s habit list  

* System display the Following list or user’s habit list  

* User select the view map option with distance  

* System display the map with habits event location that are within 5km of user’s current location  

**Exception:** If user's following list is empty or user’s habit list is empty or no habit has location or no habit within 5km  
 
* Show a message that tells the user no result is found  

# 07.01.01
**Use Case Name:** EditOffline  

**Goal:** the user can do the edit and delete activities to the habits offline and the updates will automatically be uploaded once user is connected  

**Trigger:** User selects the edit or delete option when viewing a habit event (offline)  

**Precondition:** The user must be the owner of the habit event  

**Postcondition:** On success, the new formatted habit event is saved locally and will be ready to upload as user become connected

**Basic Flow:**

* User select the edit or delete option when viewing a habit event  

* System show the detail value of event edit page or delete the event  

* System store the modified habit event locally ready to upload  

* Connected, system upload the modified habit event  




