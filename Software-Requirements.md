** _Note: These lists will be updated as we finalize the list of FR and NFR_
# Table Of Contents
[Project Goal](#project-goal)       
[Requirements Gathering Process](#requirements-gathering-process)       
[Glossary](#glossary)       

*Functional Requirements*      
1. [For New Users](#1-for-new-users)      
2. [User Dashboard](#2-user-dashboard)      
3. [Study Plan Dashboard](#3-study-plan-dashboard)        
4. [Downloads/Imports/Exports](#4-savesimportsexports)       

*Non-Functional Requirements*     
5. [For New Users](#5-for-new-users)       
6. [Database](#6-database)       
7. [Initial Setup](#7-initial-setup-of-required-user-information-before-using-nus-oracle)       
8. [User Dashboard](#8-user-dashboard)       
9. [Other requirements for system reliability](#9-other-requirements-for-system-reliability)       

# Project Goal
* To assist any CS student with planning their 4-year study in the NUS School of Computing (Computer Science).
* Provide decision support for students in module selection for upcoming semesters, based on required module prerequisites and module recommendations.
* Allow students to have more ease of mind and convenience in the study planning process.

# Requirements Gathering Process
* (The methodology of how we managed to come up with these requirements, e.g. group discussion, user survey/interviews).

# Glossary
| Term                  | Meaning       |
| --------------------- | ------------- |
| User/Student          | CS student interacting with our NUS Oracle  |
| The system            | NUS Oracle web application  |
| Academic cohort       | Defined as the year in which a student first matriculated into NUS (eg. AY14/15 would mean he or she follows the AY14/15 graduation requirements) **(B)** |
| Exemption list        | Defined as a list that contains all modules a student is exempted from **(B)**  |
| Default study plan    | Refers to a student’s current active study plan - the one that he/she is following and contains the most updated enrolled modules  |
 
***
# Requirements
> **Key user:** Any student from the NUS School of Computing Computer Science curriculum.
> **The system: NUS Oracle web application**

## Functional Requirements
### 1. For New Users
#### Signing Up
*Students should be able to:*     
1.1.  Sign up with an NUS email account (e.g. A1234567B@u.nus.edu).     
1.2.  Sign up with a custom password.   

#### Logging In
*Students should be able to:*     
1.3.  Login with their NUS email account and password.     

#### Forgetting a password
*Students should be able to:*     
1.4.  Prompt the system to reset their lost password by entering their NUS email account.     
1.5.  Receive an email containing a six-digit alphanumeric code in their NUS email account that would give them instructions to resetting their lost password.     
1.6.  Give the system the six-digit alphanumeric code to verify that the they are the ones authorised for resetting the password.     
1.7.  Confirm to set a new password after verification with the six-digit alphanumeric code.     

### Initial Setup of required user information before using NUS Oracle
*Students should be able to:*     
1.8.  Select their current academic cohort.     
1.9.  Select from 0 to 3 focus areas from a list of focus areas based on their academic cohort. **(B)**       
1.10.  Select multiple modules they have taken before from a list of NUS modules.     
1.11.  Select any other known exempt-able modules due to special NUS programmes from a list of NUS modules (e.g. early-NS or for students transferring from other universities).     
1.12.  Skip any of the selections if it does not apply to them (E.g. freshmen can choose not to select a focus area) except for their current academic cohort.     
1.13.  Select a default study plan from a list which includes an empty plan and all of the study plans for the various focus area tracks provided by Undergraduate Office.     

*System should be able to do the following:*      
1.14.  Save the list of modules that students have taken before and exempted from as list of modules the student has completed.     
1.15.  Calibrate graduation requirements based on students’ exempted list. If JC, change exempted modules to UEs. If Poly, change exempted modules to lower number of MCs to graduate. If international student, change exempted modules to either UEs or lower MCs based on the university requirements. **(B)**     

*[Not required in MVP. Low Priority.] Student's selection of modules taken before/exempted based on their previous study:*           
1.16.  Select if they are a JC, Polytechnic or an international student **(B)**      
1.17.  If they are from JC, students can select from a list of JC subjects - all the JC subjects they have taken (E.g. H2 Physics, H2 Math). **(B)**    
1.18.  If they are from Polytechnic, the system automatically places exempted modules into the exempted list based on the current academic cohort's requirements **(B)**      
1.19.  If they are international students, students can select from a list of all NUS modules to be placed into the exempted list **(B)**      



### 2. User Dashboard
#### User Dashboard | Basic functions
2.1.  Students will be directed to their default study plan immediately when they login.    
2.2.  Students should be able to see all the modules they have taken (based on whether they are a JC/Poly/International student) in their study plan. **(T)**    
2.3.  Students can add modules to any semester in their study plan.      
2.4.  Students can delete modules in any semester in their study plan.       
2.5.  Students can  rearrange modules in from one semester to another in their study plan.       
2.6.  Students can select a particular semester and shift all the modules in that semester to another semester within a study plan.      

#### User Dashboard | Advanced functions
2.7.  Students should be able to mark which study plan is to be their default study plan.     
2.8.  Students should still be able to add/delete/rearrange modules which are not available in the current semester in past semesters of choice. **(B)**      
2.9.  Students should be prompted by the system to add any prerequisite module when they attempt to add a module with unfulfilled prerequisites. **(B)**      
2.10.  Students should be able to add a module to their wishlist so that even if that module cannot be added to their current study plan in the current semester, it can help them decide whether or not to add that module into another study plan in the future.      

#### User Dashboard | Viewing module details  
2.11.  Students should be able to view module details of any selected module, e.g. description, number of MCs, prerequisites, which professor is teaching.      
2.12.  Students should be able to view whether a module is not offered anymore in any particular semester.      
2.13.  Students should be able to view the popularity of modules by looking at how many students are planning to take that module (see below for details) in the current semester.     
2.14.  The system should be able to count how many students are planning to take a module based on the number of students who selected it in their default study plan.     

#### User Dashboard | Recommended Modules
*Students should be able to:*                
2.15.  View the list of recommended modules on their user dashboard.
2.16.  View the module code and title of recommended modules in the list.      
2.17.  View the Academic Year and Semester a recommended module is offered in. **(B)**       
2.18.  View more advanced modules based on the prerequisite modules they have already taken (E.g. A student who took CS1010 in the previous semester should see CS1020 on his/her list of recommended modules).      
2.19.  View modules that other students in the same focus area chose in the list of recommended modules. **(B)**      
2.20.  Select a recommended module for a particular semester. This module will be added to their current active study plan displayed in their user dashboard.      

The system should be able to:            
2.21.  Identify modules which are prerequisites of other modules based on university requirements.      
2.22. Identify modules which are a part of a particular focus area based on CS focus area requirements.     
2.23. Identify modules popular amongst students from a particular focus area by counting the number of times those modules were chosen from that group of students.      
2.24. Indicate modules that have prerequisite modules which are still uncompleted by the student on the immediate user interface.      

#### User Dashboard | Graduation requirements
*Students should be able to:*             
2.25. See the number of MCs that they still require to graduate in any study plan.**(T)**        
2.26. See the amount of MCs they have accumulated from any study plan. **(T)**      
2.27. See which requirements that they have completed.**(T)**       
2.28. See which year and month they will they graduate in given the current study plan. **(B)**       
2.29. Check what modules are left to complete their Core Requirements. **(B)**         
2.30. Check what modules are left to complete their Science Requirements. **(B)**         
2.31. Check what modules are left to complete their University Requirements. **(B)**        
2.32. Check what modules are left to complete their focus area(s). **(B)**       
2.33. Check how many modules are left to complete their UEs. **(B)**        
2.34. Check from a single list, the requirements that are not yet completed and, if applicable, show the module, if they are unable to graduate with their current study plan. **(B)**         
2.35. Be notified with a warning if they exceeded 60 MCs for Level-1000 modules in their current study plan.         

#### [Not required in MVP. Low Priority.] User Dashboard | Technical Assistance
2.36. Students should be able to prompt the system and ask for guidance or tips in utilizing NUS Oracle functions. **(T)**       
2.37. Students should be able to report any technical difficulty that they experience in using NUS Oracle via email to the   current developers of NUS Oracle. **(T)**        

### 3. Study Plan Dashboard
#### Study Plan Dashboard | Management of all Study Plans
*Students should be able to:*          
3.1. Create a new study plan.      
3.2. Duplicate a study plan by copying all of that study plan's modules over to the new study plan, so students who only need to make minor adjustments do not need to choose from a list of modules all over again.      
3.3. Duplicate a study plan by preserving modules they have taken before and making subsequent uncompleted semesters a blank slate.         
3.4. Delete a study plan.       
3.5. Rename a study's plan title.       
3.6. Rename a study plan's description.       
3.7. Edit focus area(s) subscribed by any particular study plan so that they have the flexibility to experiment with study plans for the different CS focus areas.         

### 4. Saves/Imports/Exports
*Students should be able to:*         
4.1. Share their study plan for another valid user to view by sending them a direct code to that study plan.     
4.2. Import their study plan from a valid user's study plan on NUS Oracle by inputting the direct code to that study plan into the system.     
4.3. Edit imported study plans as if it were their own without changing the study plan of the user they imported it from.      
4.4. Download their study plan as PDF format onto their computer for offline-use.     
4.5. Download their study plan as JPG format onto their computer for offline-use.     
4.6. Download their study plan as PNG format onto their computer for offline-use.     
***


## Non-functional Requirements
### 5. For New Users
#### Signing Up
5.1. Password creation should prompt students to use at least 1 digit, 1 symbol, 1 lowercase letter and 1 uppercase letter.       
5.2. If user inputs a password that does not have the required type of symbols (as listed above), an error should be shown to the user telling him/her what symbol is still needed.       

#### Logging In
5.3. One student account should only be allowed to log in once at a time.      
5.4. Login should only allow at most 5 password guesses before prompting if student forgot password.         

#### Forgetting a password
5.5. Six-digit verification code that is sent to student’s NUS email address should be voided after resetting his/her password using the verification code.     
5.6. Six-digit verification code should be voided after 15 minutes.     

### 6. Database
6.1. Student accounts should not be allowed administrative privileges to manipulate any part of the database.     
6.2. The system should not be vulnerable to data-embedded commands that force it to manipulate the database in unintended ways, e.g. database injection attacks.     
6.3. The system should ensure that all HTTP POST parameter values are validated against character whitelists to prevent database injection attacks.     
6.4. The system should save students’ personal information in the database using a salted, 1-way encryption algorithm with SHA-256 so that no text-based representation of the students’ personal information is ever stored in the database.     

### 7. Initial Setup of required user information before using NUS Oracle
*Students should be able to:*        
7.1. Input required setup data (academic year, focus area [optional], and exempted modules) in less than 7 clicks.     
7.2. Input required setup data (academic year, focus area [optional], and exempted modules) within 5 minutes.     

### 8. User Dashboard
#### User Dashboard | Basic functions
8.1. A study plan should allow for the planning of at least 6 semesters of a student's candidature in the CS degree programme.     
8.2. When students add/delete/shift a module to/from their study plan, the action should have a total lag time of at most 100ms before the result of the action appears on the user interface.     
8.3. The system should not prevent the student from adding unavailable modules into any semester of a study plan so that it is clear to the student user that the module is an invalid entry into the study plan.     
8.4. System should prompt to shift any module that does not fulfil the requirements given in the current semester of the study plan to the earliest semester available.**(B)**     
8.5. The User Dashboard should be viewable on a mobile device, but functionality involving editing of a study plan need not be supported.     

#### User Dashboard | Viewing module details
8.6. Unavailable modules should be indicated clearly with a font/colour styling distinct from all other text on the page on the user dashboard containing the user's study plan.     

#### User Dashboard | Graduation requirements
8.7. Verification of whether a study plan can allow the student to graduate successfully should be done in real-time.
8.8. System should show a warning that pinpoints the module that will cause a delay in graduation.**(B)**     

#### User Dashboard | Recommended Modules 
8.9. Recommended modules should not be a module that is precluded.      
8.10. Recommended modules should not be a module that is already taken by a student.      
8.11. List of recommended modules should not exceed 8 items in the list to avoid visual clutter on the interface.     

#### Study Plan Dashboard | Management of all Study Plans
8.12. Creating/duplicating/deleting a study plan should have a total lag time of at most 100ms before the result of the action appears on the user interface.     
8.13. Renaming/editing the description/editing the focus area(s) of a study plan should have a total lag time of at most 50ms before the result of the edit appears on the user interface.     

### 9. Other requirements for system reliability
9.1. After every user action that changes his/her study plan, the user's progress should be saved to the database, so that the user can simply continue from where he/she left off in another login session.     
9.2. Module information and degree requirements should be updated once every semester, for the present academic semester, to ensure information is reliable and up-to-date.     


