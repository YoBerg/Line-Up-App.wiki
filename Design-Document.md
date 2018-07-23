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
​
## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
​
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
- UserService (perhaps)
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
[List of tasks to complete the implementation of features]
- Manage lines.
- Line functionality (people move up in line).
- Notifications when you are at a certain spot in the line.
- User test line creation and management.
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Settings
- Polish looks and details
- Animations