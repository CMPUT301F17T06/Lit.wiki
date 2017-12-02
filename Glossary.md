This is the Glossary

**filter:** an object that blocks things with certain characteristics while allowing the rest to pass through.

**Habit:** A Habit class object created owned by a user. Has attribute title, schedule, location, etc..

**Location:** A Location class object. Used as an attribute of Habit.

**habit title:** means exactly the title string attribute of habit class object

**habit location:** A Location attribute set by the user when habit created, indicating where the habit should take place.

**habit reason:** A string attribute of habit. Should explain and describe the habit.

**habit event ID:** the unique ID assigned to a habit when created. Can be used to uniquely identify habit.

**habit event:** A combination of habit name, and its detail info (includes: reason, frequency, owner ..?). Each habit event will be assigned a unique habit event ID.

**habit history:** A list of habit events. Each entry will contain minimal information regarding habit event that is sufficient to differentiate it. This includes but not limited to:
* habit ID
* habit name
* timestamp of when this habit event was created. 

**owner:** In the context of 'habit owner' and 'habit event owner',...etc. A user who has created the object of the context (i.e. 'habit, 'habit event') granting them privileges to edit or delete said object. 

**reverse chronological order:** new to old.

**system:** a program that contains codes which allows the app function 

**update:** the change of old data with new data

**user ID:** the unique ID assigned to the user when register. Can be used to uniquely identify user.

**user:** A registered user, can create habit event and be the owner of that event. Should be assigned a unique ID when register.

**user profile:** A collection of detail info of a user, including register date, habits owned, following status for each habit, and ..?

**view:** Has two meanings depending on context:
* In the context of "A user can view habits", it means see (the act of looking)
* In the context of "System returns to previous view", it means screen

**FilterHabitMap：**   A map contains the location of the habits in filtered habit list

**FollowingHabitMap:** A map contains locations of habits in the user following list

**HabitDistanceMap:** A map contains locations of habits in user’s habits or following users’ habits that is within 5km  from user current location.

**Following users:** Other users that grant the permission to be followed by user.


**License:**

Copyright 2017 Max Schafer, Ammar Mahdi, Riley Dixon, Steven Weikai Lu, Jiaxiong Yang

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
