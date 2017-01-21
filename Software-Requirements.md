** _Note: These lists will be updated as we finalize the list of NFR and FR_
# Table Of Content 
[Project Goal](#project-goal)

# Project Goal
* To assist any CS student with planning their 4-year study in the NUS School of Computing (Computer Science).
* Provide decision support for students in module selection for upcoming semesters, based on required module prerequisites and module recommendations.
* Allow students to have more ease of mind and convenience in the study planning process.

# Requirements Gathering Process
* (The methodology of how we managed to come up with these requirements, e.g. group discussion, user survey/interviews).

***
# Glossary
**Cohort:**  
Defined as the year in which a student first matriculates into NUS (eg. AY14/15 would mean he or she follows the AY14/15 graduation requirements)  
**Exemption list:**  
Defined as a list that contains all modules which a student is exempted from.

***
# Requirements
> **Key user:** Any student from the NUS School of Computing Computer Science curriculum.

## Functional Requirements
### Login
Students can:   
* Sign up with NUS email account and a password  
* Login with username(REMOVE?)/NUS email account and password.  
* Retrieve his/her password if he/she forgot by sending a recovery password email to their NUS email. **(B)**     

### Initial Setup of required user information before using NUS Oracle
Students need to provide the following:  
* Their current cohort.  
* Select up to 3 focus areas from a list of focus areas given their cohort **(B)**  
* Select if they are from JC, Polytechnic or an international student **(B)**  
* If they are from JC, select from a list of JC subjects all the JC subjects he or she has taken so the system can automatically place modules into the exempted list. **(B)** 
* If they are from Polytechnic, automatically place exempted modules into the exempted list based on the current cohort's requirements **(B)**  
* If they are international students, select from a list of all NUS modules to be placed into the exempted list **(B)**  
* Whether they are JC/Polytechnic/international(others) students, so that the application will not recommend modules that they do not need to take.  
* Any other known exemptable modules due to special NUS programmes (e.g. early-NS or for students transferring from other universities).  
  
System should be able to do the following:
* Calibrate graduation requirements based on exempted list. If JC, change exempted modules to UEs. If Poly, change exempted modules to lower number of MCs to graduate. If international student, change exempted modules to either UEs or lower MCs based on the instructions given by the university. **(B)**  
  
### User Dashboard (_or homepage_)
#### User Dashboard | Basic functions
* Students can add modules of choice to their study plan in specific semesters
* Students can delete modules of choice to their study plan.
* Students can rearrange modules on their study plan to other semesters of their choice.
  
* Students will be able to mark which study plan is their desired study plan
* Students will be directed to their desired study plan immediately when they login to NUS Oracle after initial setup.
  
* Students will be able to quickly select completed semesters' modules and populate their first study plan based on their current academic year.
* Students should still be able to add modules of choice to past semesters where the module was available.
* Students can be given an option to add a module to their wishlist so that even if that module cannot be added to their current study plan, it can help them decide whether or not to add that module into another study plan in the future.
* Students should be prompted to add any pre-requisite modules when they try to add a module where the pre-requisites are not fulfilled. **(B)**

#### User Dashboard | Viewing module details and graduation requirements
* Students can view modules details of any selected module, e.g. description, number of MCs, prerequisites.
* Students should be able to view the modules they have taken/have already taken in the semesters of their candidature. 
* Students can verify if their current study plan allows them to graduate successfully.
* Students should be able to check which year will they graduate given the current study plan. **(B)**
* Students should be able to check a list of requirements that are currently unfulfilled, if they are unable to graduate with their current study plan.
* Students should be able to check if they exceeded 60 MCs for Level-1000 modules in their current study plan.
* Students should be able to see whether a module is not offered anymore in any particular semester.
* Students' study plans should be able to be saved automatically so that they do not need to worry about loss of information.

#### User Dashboard | Recommended Modules
* Students can view recommended modules when they start planning based on his/her current academic year and focus area(s).
* Students can check what is their progress of completing their focus area(s) when deciding what recommended modules to pick.
* Students can view recommended modules when they start planning based on his/her seniors' study plan corresponding to his/her focus area(s).
* Students can view the popularity of recommended modules by looking at how many students are planning to take that module in this current semester. 

### Study Plan Organisation
Students should be able to:
* Create a new study plan.
* Duplicate a study plan by copying all of that study plan's modules over to the new study plan, so students who only need to make minor adjustments do not need to choose a set of modules all over again.
* Duplicate a study plan by preserving previously passed/cleared modules and making subsequent uncompleted semesters a clean slate.
* Delete a study plan.
* Rename study plan titles.
* Rename study plan descriptions.
* Edit focus area(s) subscribed by any particular study so that they have the flexibility to experiment with study plans for differing focus areas.
* Bulk shift a one semester's worth of modules to another semester within a study plan.
* View modules as either available/unavailable in a particular semester within a study plan.
  
### Saves/Imports/Exports
Students should be able to:
* Import their study plan from someone else's study plan on NUS Oracle and edit it as if it were their own without changing the other person's study plan.
* Export their study plan for others to view, as long as they have access.
* Export their study plan for others to edit, as long as they have access.
* Download their study plan onto their computer for offline-use.
* Print their study plan from their web browser in their favourite file formats (e.g. .pdf or .png).
***

## Non-functional Requirements
### Login
* Login should allow any user at least 3 popular email accounts to log in, e.g. yahoo, gmail or facebook.
* One user account should only be allowed to log in once at a time.
* User accounts should never be allowed administrative privileges to manipulate other users' data.
* Login should only allow at most 5 username or password guesses before prompting if user forgot username/password.
* Forget-username-system should not allow unauthorised people from retrieving a valid user's username or email address.
* Forget-password-system should not allow unauthorised people from retrieving a valid user's password.
* Forget-password-system and Forget-username-system should have 2-factor-authentication so that student user's private information will not be illegally accessed by unauthorised people.

### Database
* NUS Oracle should not be vulnerable to data-embedded commands that force it to manipulate the database in unintended ways, e.g. SQL injection attacks.
* NUS Oracle should ensure that all HTTP POST parameter values are validated against character whitelists to prevent database injection attacks.
* NUS Oracle should save users' personal information in the database using a salted, 1-way encryption algorithm (e,g, SHA256) so that no text-based representation of the users' personal information is ever stored in the database.

### Initial Setup of required user information before using NUS Oracle
Students should be able to:
* Input required setup data (academic year, focus area [optional], and exempted modules) in less than 7 clicks.
* Input required setup data (academic year, focus area [optional], and exempted modules) within 5 minutes on average.

### User Dashboard (_or homepage_)
#### User Dashboard | Basic functions
* A study plan should allow for the planning of at least 6 semesters of a student's candidature.
* When students add/delete/shift a module to/from their study plan, the action should have a total lag time of at most 100ms before the result of the action appears on the user interface.
* The system should not prevent the user from adding unavailable modules into any semester of the user's study plan so as to not give the user annoying restrictions.
* System should prompt to shift any modules that do not fulfil the requirements given the current study plan to the earliest semester available.**(B)**
* The User Dashboard should be viewable on a mobile device, but functionality involving editing of a study plan need not be supported.

#### User Dashboard | Viewing module details and graduation requirements
* Verification of whether a study plan can allow the student to graduate successfully should be done in real-time.
* Unavailable modules should be indicated clearly to the user using striking colours or indicative elements, e.g. red font or exclamation mark icons. 
* System should show a warning that pinpoints the module that will cause a delay in graduation.**(B)**

#### User Dashboard | Recommended Modules
* Recommended modules should not be a module that is precluded. 
* Recommended modules should not be a module that is already taken by a student. 
* Recommended modules that have prerequisites which are not yet met by students should be indicated on the immediate user interface for him/her to take note of.

### Study Plan Organisation
* Creating/duplicating/deleting a study plan should have a total lag time of at most 100ms before the result of the action appears on the user interface.
* Renaming/editing the description/editing the focus area(s) of a study plan should have a total lag time of at most 50ms before the result of the edit appears on the user interface.

### Other requirements for system reliability
* After every user action that changes his/her study plan, the user's progress should be saved to the database, so that the user can simply continue from where he/she left off in another login.
* Module information and degree requirements should be updated once every semester for the current semester, to ensure information is reliable and up-to-date.