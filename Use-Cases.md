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

