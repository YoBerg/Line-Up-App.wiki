# Line Up App
You will be able to create and join lines (waiting lines) online with this app!
​
## Audience
For people who go to or host events often that require a wait list. (events scale up to restaurant wait lists and lines for rides at amusement parks). This app is helpful to them because hosts can easily see the length of their line and handle members of the line while the line members have the capability of doing more productive stuff aside from standing in a line for an extended period of time.
​
## Experience
A user opens the app, they would log in so line hosts can identify them. After doing so they are free to find and join a line based on distance or name. They can close the app and wait and do other things until they are notified when they have reached a certain spot in the line.
​
# Technical
## Models
- `User` User Default Model
  - `username: String`
  - `UID: String`
- `Line` Line Table Cell Model
  - `name: String`
  - `waitTime: Int`
  - `members: Array`
  - `creator: String`
​
## Views
- Main View
  - Lets users find lines by location.
  - Segue into other views (create a line, and show lines you're in).
- ​Login View
  - Introduce the user to the app (starter view).
  - Allow the user to log in or register.
- Found Lines View
  - Displays lines based on name query.
- Create Line View
  - UI for user to input values for a new line.
- Display Line Info View
  - Displays Info about a specific line.
  - Allow a user to join a line.
- My Lines View
  - Displays lines based on ownership by the user.
- Manage Lines View
  - Edit your own line.
  - View info about your line.
  - Move the line up a spot.
  - Kick line members.
  - Delete the line.
## Controllers
- Main View Controller
  - Segues data from user to database for querying.
- Login View Controller
  - Authenticate or log in users..
- Main Line Finder Table Cell Controller
  - Locate and display lines that are nearby.
- Create Line View Controller
  - Adds a line to the database with settings from user input.
- Display Line View Controller
  - Displays information about a line from the database.
- Search Lines Table View Controller
  - Pull data from database based on user query.
- Search Lines Table View Cell
  - Display data from Search Lines View Controller.
- My Lines Table View Controller
  - Displays all of the user's current lines.
​- My Lines Table Cell Controller
  - Displays immediate information about select line.
  - Segues information to Display Line View Controller.
- Manage Line View Controller
  - Display information about the user's line.
  - Manage certain options such as kicking members of your line.

## Other
- Constants
  - Manages constants to reduce risk of misnamed strings.
- UserService
  - To service the User model with Firebase
​
# Weekly Milestone
## Week 4 - Usable Build
- Segues into other views.
- Log in and authentication.
- Create / delete lines.
- Test data (lines) for users to interact with.
- Display line info.
​
## Week 5 - Finish Features
- Manage lines.
- Line functionality (people move up in line).
- Notifications when you are at a certain spot in the line.
- Improve search algorithm.
- User test line management.
- Implement any user feedback.
​
## Week 6 - Polish
- Settings
- Polish looks and details
- Animations