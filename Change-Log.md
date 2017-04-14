**Change Log** lists down features that are implemented after every each week sprint and is **visible** from the web page. 

## Pre CA 2 SPRINT
### Week 5
* **Dashboard**
    - Static UI skeleton 
* **DataBase**
    - Added Planner Collection & Schema
    - Added Semester Schema 
    - Added Module  Collection & Schema
### WEEK 6
* **Side Bar**
    - Side Bar planned tabs are set up. Users are able to navigate between tabs 
    - Provided Skeleton UI Component for Graduation Requirement Checker 
* **Database**
    - Server-side DB was set up. Application now could communicate with the database at the server side. 
    - Added Student Schema 
### WEEK 7
* **Log In Page** 
    - New Log In Page for User to Log In and Sign up. Users will be led to log in page if not signed in.
* **User Profile**
    - Application now required Users to sign up to use the complete features.
    - Supportted check if User signed up with NUS email - Only email ending with '@u.nus.edu' can sign up for the application.
* **First Time SetUp** 
    - Application required first time User to set up the following Data: Academic Year, Course Major, and Previous Education
* **Student Planners**
    - Supported Addition and Deletion of Study Planner.
    - Supported Addition and Deletion of new Academic Row in Study Planner.
    - Supported Addition, Deletion and Searching of Module to Study Planner. 
* **DashBoard Sidebar**
    - Profile Tab
        - Profile Tab now display User's email
        - Profile Tab now display User's list of exempted and waived module. Modules can be added or deleted by User
        - Profile Tab now displays other User's important information : Academic Cohort and Previous Education
        - User can edit their respective Academic Cohort and Previous Education
    - Log Out Button 
        - User can Log out using the log out button in the tab list or the Log Out button in the profile tab. 
    - Others
        - SideBar Tab now display its name on mouse hover.
* **Database** 
   - Added Meteor.Users collection from the meteor package. 
   - Connected Meteor.Users with Student Collection. Upon successful creation and set up, User will have their respective Student's document
   - Added Academic Cohort Collection 
   - Populated Server side DB with sample Computer Science Module. 
### WEEK 8
* **General** 
   - Fixed bug where user can be directed to the app page even though they are not logged in 
* **Student Planner**
   - Added Warning when User wants to delete Study Plan
   - Fixed Bug where academic year planner always shows 1 year ahead than it should 
   - Fixed Bug where caret button still appears when editing study plan name
   - Fixed Bug where dropdown on study plan options is out-of-place
   - Updated the Addition and Deletion Academic Year button to be less conspicuous.
   - Updated 'Change' text on Study plan to 'Rename'
* **Dashboard Sidebar**
   - Fixed Bug where side panel disappear when resizing windows 
   - Added react tool tip component to exempted and waived modules to provide explanation
   - Removed Placeholder Tabs
   - Updated Module Searchbar for waived/exempted modules of users.
   - Updated edit of User's Academic Cohort and previous education to Dropdown option (from originally editable fields)
   - Styled Graduation Requirement List 
* **Database**
   - Module Collection Database used Module information from NUSMOD. Thanks Adrian!
### WEEK 9
* **User Profile**
    - Fixed Bug where user profile cannot be verified when user is still signed in and want to go to the dashboard directly 
    - Verification email to verify user will now be sent upon Sign Up.
    - Added support for changing forgotten password in both front page and user's dashboard. 
* **Student Planner** 
    - Updated module search bar logic to support searching by module name 
    - Added Cancel Button in the pop up window when deleting planner
    - Added text for addition of Academic Row button at the bottom
    - Updated Dropdown caret on planner tab to be always visible.
    - Fixed Bug where Swap and Rename icon are swapped. 
* **Sidebar** 
    - Updated waived and exempted module explanation. 
* **DataBase** 
    - Populated the database with information about graduation requirement, focus area and module equivalence to prepare for graduation checker   
## Post-CA 2 Sprint
### WEEK 10
### WEEK 11
### WEEK 12
### WEEK 13