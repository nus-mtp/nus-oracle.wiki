# Table Of Contents  
[Introduction](#introduction)      

**Study**  
* [User #1](#user-1-male-year-two-from-junior-college)   
* [User #2](#user-2-male-year-two-from-junior-college)
* [User #3](#user-3-male-year-four-from-polytechnic) 
* [User #4](#user-4-female-year-three-from-polytechnic) 
* [User #5](#user-5-male-year-three-from-junior-college)   

**Overall Evaluation**  
* [Security](#security)     
* [Setting up of module planner](#setting-up-of-module-planner)   
* [Prompt guide](#prompt-guide)   
* [UI bug](#ui-bug)   
* [Sidebar interactions with main dashboard](#sidebar-interactions-with-main-dashboard) 
* [Positive support](#positive-support)     

# Introduction

## What is Think Aloud Protocol
A think aloud protocol consist of observing a user working with an interface. The users would express their thought process concurrently. This includes the things that they ponder, like and dislike at that moment.

## Approach
We have decided to conduct an open-ended task as we felt that the task could be general enough for users to do self-explanatory. It was not necessary to dissect task further into specific tasks. 

Task:
> Using this app, create a study planner for yourself, and discover the other features that are installed for you

## Demographic
We approached five different Computer Science students from different years, gender and backgrounds.

# Study
## User #1: Male, Year Two from Junior College
* He mentioned a display issue on Safari, there was a misalignment.
* Was not sure that he was supposed to register or just log in
* Appreciates the straightforward interface, users know what they are supposed to do
* Was annoyed by the password restrictions and registering of account
* Happy with the response
* Got shocked with the redirecting system (rerouting) after users are logged in
* Comments that "Untitled" study planner tab was not clear enough to be renamed
* Was expecting the blank page to be the current year, not his first year.
* Happy with the search tool, code and name
* Took a long time to recall the past modules that he had taken
* Confused after typing his module, not sure what to do after filling up his plan
* He was not sure how to continue even after pressing the Requirements Tab
* Comment that the alphabets of the module code could be bolded (**cs**1010)
* Log out button not clear
* Not able to see GER Options
* Was hoping that modules details could be seen not just by hovering, but by clicking as well.
* Comment that mounting information should be arranged in the order of future
* Suggest having more customisable layout for viewing module fulfilment

## User #2: Male, Year Two from Junior College
* Not sure if he is registered yet (if the log in is an existing NUS account)
* Not a fan of having such secure password access
* Impressed with the verification access
* Confused with the term of Academic Cohort, prefers the use of matriculation year.
* Accidentally pressed a wrong module plan, couldn't undo.
* He was unable to recall the modules that he had taken
* Appreciates that the unterface uses recall over recognition
* Would like to have some means of error prevention, he typed CS2103, but wanted CS2103T as he typed too fast.
* Arrangement of module code are not alphabetical, and Science II is behind Science I
* Mentioned that CS3882 (NOC module) is not on system
* Happy with the clarity of waiver vs exemption
* PC1221 is not able to taken by non-O level Physics students -> not able to graduate
* 15/16 batch does not have "Asking Question" Genre of the ULR yet
* Not sure which of his modules taken has been linked to the graduation requirements
* Logged out by accident, not able to get a confirmation
* In registration, he suggested to have "@u.nus.edu" concatenated at the back add convenience in logging in.
* Tried to click on the Big icons in the sidebar, but no response so far.
* CS students would try to search for "Orbital" but was not able to add module
* Like the graduation interface
* In the graduation interface, nice to have a form of indication on the available sem to take.
* Encouraging factor for us to take note of future modules database as well.

## User #3: Male, Year Four from Polytechnic
* Assumed to be the account that’s similar to IVLE, did not know he needs to create new account
* Confused “Create a new study plan” not so obvious as a title, assumed to be a clickable
* Didn’t know sidebar is a separate scroll panel
* Panel is blocked, dropdown from (my academic cohort)
* In the profile change, should receive feedback once changed.
* Added all the modules into sem 1 instead of separating into sem 2
* Graduation requirements: clicking the modules with no feedback. Can link to the existing module if green.
* Figured out what is green and white eventually
* Improvement Feedback, leads to insecurities while adding, changing stuff. Animation, micro-interaction design
* Not sure what was profile picture, cs degree requirement icon for. Expect it to be clickable but no response.
* UI not responsive enough (overflow text, can scroll left and right)

## User #4: Female, Year Three from Polytechnic
* She has forget password, but was able to restore it.
* Overwhelming options of suggested modules when first created
* Decided to start from scratch, poly students have different plan
* “New academic year” confused in terminology with “my academic cohort”
* Going by memory, would use existing excel sheet but not present at the moment.
* Suggestion to use IVLE as it is able to see existing modules taken, along with exempted modules from poly, it can be used to set up account
* Annoyed: Search query disappears after going to a new tab.
* Stuck after adding modules, needed to be prompt.
* Side panel not in focus was not obvious enough
* Logging out bug
* Expressed overall convenience


## User #5: Male, Year Three from Junior College
* Had similar assumption that system is based on the similar NUSid database. Doesn’t feel safe logging in
* Feel troublesome in creating an account
* Suggested planner: Not sure if blue vs orange is || or &&
* Was wondering about the preclusion issue(not removed, no conflict etc)
* Happy with the product in general


# Overall Evaluation
## Security
Through this user evaluation, we found that we need to reconsider the level of the needed security. We have established a security that requires students to use passwords containing alphanumeric characters, upper and lower case. This has come counterproductive as they felt that it was actually a pain point instead. Further evaluation has concluded that we might not need such high level of security as users felt that convenience and practicality has been compromised for the sake of security.

## Setting up of module planner
Most users experience the struggle of setting up their user account because there are many modules that they have to recall. Most users suggest us in accessing the IVLE website in our further iterations.

## Prompt guide
First-time users were unsure of what to do after setting up and are not able to see the features that are available, despite being available in the sidebar. Possible consideration to improve is to have integrated tutorials to guide users.

## UI bug
It seems that there are web platforms that are not able to fully capture our team's UI design, leading to overflow text, misalignments and scrolling issues. It is surprising to us as Meteor and React has been known for its responsive capabilities. Our team needs to pursue in further investigations.

## Sidebar interactions with main dashboard
Many felt that the sidebar seems to blend into the background. Improvements can be done by showing micro-interactions with the dashboard, and module connections between the requirement basket and the modules on the planner.

## Positive support
Most users are extremely positive with our project. Many have been spontaneous in asking us to pursue with this project.

