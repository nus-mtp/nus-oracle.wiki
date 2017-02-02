# Table Of Contents
**General**    
[Project Goal](#project-goal)       
[Requirements Gathering Process](#requirements-gathering-process)       
[Glossary](#glossary)       

**Functional Requirements**      
1. [For New Users](#1-for-new-users)       
2. [Initial Setup](#2-initial-setup-of-required-user-information-before-using-nus-oracle)      
3. [User Dashboard - Basic and Advanced functions](#3-user-dashboard--basic-functions)        
4. [User Dashboard - Viewing module details](#4-user-dashboard--viewing-module-details)       
5. [User Dashboard - Recommended Modules](#5-user-dashboard--recommended-modules)       
6. [User Dashboard - Graduation Requirements](#6-user-dashboard--graduation-requirements)       
7. [Study Plan Dashboard - Management of all Study Plans](#7-study-plan-dashboard--management-of-all-study-plans)       
8. [Study Plan Dashboard - Viewing Study Plans](#8-study-plan-dashboard--viewing-study-plans)       
9. [Imports and Shares](#imports-and-shares)       
10. [System Administrators](#system-administrators)       

**Non-Functional Requirements**    
1. [Usability](#usability)    
2. [Validity](#validity)    
3. [Reliability](#reliability)   
4. [Performance](#performance)   
5. [Security](#security)   

# Project Goal
* To assist any CS student with planning their 4-year study in the NUS School of Computing (Computer Science).
* Provide decision support for students in module selection for upcoming semesters, based on required module prerequisites and module recommendations.
* Allow students to have more ease of mind and convenience in the study planning process.

# Requirements Gathering Process
These requirements were created through many rounds of discussion, user surveys and user interviews.
User interviews were conducted on an approximately equal proportion of Year 1, 2, 3 and 4 students and sought to understand their pain points whenever they had to plan their modules. Each of us from RainbowHead Studios spent 10 minutes conversing with our interviewees to understand how they usually plan their modules and what we can do to make that process less painful.

You will find the summarized list of requirements we have for NUS Oracle down below. We're open for any sort of feedback, so please feel free to send us a comment or message for any suggestions! Thank you!

# Glossary
| Term                  | Meaning       |
| --------------------- | ------------- |
| User/Student          | CS student interacting with our NUS Oracle  |
| The system            | NUS Oracle web application  |
| The system  administrator          | NUS SoC official in-charge of ensuring module info and grad requirements are updated for all users/students   |
| Academic cohort       | Defined as the year in which a student first matriculated into NUS (eg. AY14/15 would mean he or she follows the AY14/15 graduation requirements) **(B)** |
| Exemption list        | Defined as a list that contains all modules a student is not required to take and not converted to UEs. **(B)**  |
| Waived list        | Defined as a list that contains all modules a student is not required to take but have to be converted to UEs. **(B)**  |
| Completed list        | Defined as a list that contains all modules a student have completed before entering NUS in Year 1 Semester 1. **(B)**  |
| Default study plan    | Refers to a student’s current active study plan - the one that he/she is following and contains the most updated enrolled modules  |
 
***
# Requirements
> **Key user:** Any student from the NUS School of Computing Computer Science curriculum.       
> **The system:** NUS Oracle web application.       
> **The system administrator:** System administrators are the people who ensure NUS Oracle's module information and graduation requirements are up-to-date and checked by a school official.      

## Functional Requirements
### 1. For New Users    
#### Signing Up    
*Students should be able to:*    
1.1. Sign up with an NUS email account (e.g. A1234567B@u.nus.edu).    
1.2. Sign up with a custom password.    
    
*System should be able to:*    
1.3. Prompt users when they are typing in their passwords to use at least 1 digit, 1 symbol, 1 lowercase letter and 1 uppercase letter.    
1.4. Show an error if user inputs a password that does not have the required type of symbols (as listed in 1.3), telling the user what symbols were not used in the password.    
    
#### Logging In    
*Students should be able to:*    
1.5. Login with their NUS email account and password.    
1.6. Sign out of NUS Oracle.    
    
*System should be able to:*    
1.7. Prompt user to recover password if they forgot their passwords after 5 guesses.    
    
#### Password Recovery (Forget Password)    
*Students should be able to:*    
1.8. Prompt the system to reset their lost password by entering their NUS email account.    
1.9. Receive an email containing a six-digit alphanumeric code in their NUS email account that would give them instructions to resetting their lost password.    
1.10. Give the system the six-digit alphanumeric code to verify that the they are the ones authorized for resetting the password.    
1.11. Confirm to set a new password after verification with the six-digit alphanumeric code.    
    
*System should be able to:*    
1.12. Void the six-digit verification code that is sent to student’s NUS email address after resetting his/her password.    
1.13. Void the Six-digit verification code after 15 minutes.    
    
    
### 2. Initial Setup of required user information before using NUS Oracle    
*All JC and Poly students should be able to:*    
2.1. Select their current academic cohort.    
2.2. Select whether they are from Polytechnic or JC.       
2.3. Select from 0 to 3 focus areas from a list of focus areas based on their academic cohort.          
---- i. Skip selection if it does not apply to them (e.g. freshmen can choose not to select a focus area).    
    
*JC Students should be able to:*    
2.4. Select at least 1 JC subject from a list of all JC subjects (e.g. H2 Physics, H2 Math) which represents all the subjects that they completed during their A-levels.    
2.5. View the NUS modules that they are exempted from based on selected JC subjects before confirmation.    
     
*Poly Students should be able to:*    
2.6. Select an NUS module from a list of all NUS modules which represents all the modules they are exempted from as part of their Polytechnic diploma.     
---- i. Skip selection if it does not apply to them (e.g. some poly students might not be exempted from any NUS modules).       
2.7. View the NUS modules that they are exempted from based on selected NUS modules before confirmation.     
2.8. Select a starting study plan template from a list which includes:    
---- i. A blank plan where the students can start from scratch.    
---- ii. A partially filled plan with only CS core modules.    
---- iii. Any of the suggested study plans for the various focus area tracks provided by UG Office website.    
    
*System should be able to do the following:*    
2.9. Give a warning if the student:          
---- i. Did not input their academic cohort.    
---- ii. Did not input whether they were from JC or Poly.    
2.10. Add a student's exempted modules MCs to the total number of MCs they have earned in NUS.     
2.11. If student is from JC, convert NUS modules with special cases (e.g. PC1221 and MA1301) as specified by the module administrator to UEs. This is done by reducing the number of MCs for the requirements of those modules and adding the corresponding number of MCs to UE modules. (e.g. for PC1221, reduce number of MCs required to complete Math & Sciences by 4 and add 4 to the number of MCS for the UE requirement)       
     
#### [Not required in MVP. Low Priority.] Student's selection of modules taken before/exempted based on their previous study:    
2.12.  Select whether they are a JC, Polytechnic or an international student.       
2.13.  If they are international students, students can select from a list of all NUS modules to be placed into the exempted list.         
2.14. If international student, change exempted modules to either UEs or lower MCs based on the university requirements as specified by module coordinator.       
     
    
###  User Dashboard    
#### 3. User Dashboard | Basic functions    
*Students should be able to:*    
3.1. Be immediately directed to their starting study plan, if they are newly signed up users, chosen during initial setup.    
3.2. Have their starting study plan set as the default study plan if they are newly signed up users.    
3.3. Be directed to their default study plan, if they are return users, immediately when they login.    
3.4. Add modules to any semester in their study plan.     
3.5. Delete modules in any semester in their study plan.    
3.6. Shift one module from one semester to another in their study plan.    
3.7. Bulk shift all the modules in one semester to another semester within a study plan.    
    
*The system should be able to:*    
3.8. Allow for at least 6 semesters of a student's candidature in NUS SoC (CS) in the study plan.     
3.9. Prevent students from adding unavailable modules into any semester of a study plan so it is clear that the module is an invalid entry into the study plan.    
3.10. Prevent students from adding precluded modules so that it is clear to them that they cannot take that module anymore. (e.g. A student who completed CS1010 cannot add CS1010J or CS1010E to their study plan)        
3.11. Prevent students from adding identical modules so that it is clear to them that they cannot take that module anymore. (e.g. A student cannot add CS1010 if they already have it in their study plan)        
3.12. Prompt user to shift any module that does not fulfil the requirements given in the current semester of the study plan to the earliest semester available. **(NOTE: RECONSIDER)**     
    
#### User Dashboard | Advanced functions    
*Students should be able to:*    
3.13. Mark any study plan to be their default study plan.    
3.14. Add/delete/rearrange modules not available in the current semester in past semesters of choice.         
3.15. Be prompted by the system to add any prerequisite module, in any semester of their choice, when they attempt to add a module with unfulfilled prerequisites. (e.g. If a student selects CS2010 without completing CS1020, then the system should prompt the student to add CS1020 into study plan.)      
3.16. Add a module to their wishlist so that even if that module cannot be added to their current study plan in the current semester, it can help them decide whether or not to add that module into another study plan in the future.    
3.17. Toggle a module active/inactive in their study plan so they can add "temporary" modules they wish to consider. (e.g. placing CS1020 and CS2020 in the same semester but toggle one of them inactive).         
3.18. Drag and drop modules to move them between semester module lists.        
3.19. Select multiple modules to batch drag and drop.    
    
#### 4. User Dashboard | Viewing module details    
*Students should be able to:*    
4.1. View module details of any selected module, e.g. description, number of MCs, prerequisites, who the teaching professor is.    
4.2. View whether a module is not offered anymore in any particular semester.    
4.3. View the popularity of a module by looking at how many students are planning to take that module (see below for details) in the current semester.    
    
*The system should be able to: *    
4.4. The system should be able to count how many students are planning to take a module based on the number of students who selected it in their default study plan.    
4.5 Indicate unavailable modules clearly with a font/color styling distinct from all other text in the study plan.    
    
#### 5. User Dashboard | Recommended Modules    
*Students should be able to:*    
5.1. View the list of recommended modules on their User Dashboard.    
5.2. View the module code and title of recommended modules in the list of recommended modules.    
5.3. View the Academic Year and Semester a recommended module is offered in. **(B)**    
5.4. View more advanced modules based on the prerequisite modules they have already taken (E.g. A student who took CS1010 in the previous semester should see CS1020 on his/her list of recommended modules).    
5.5. View popular modules that other students in the same focus area chose in the list of recommended modules. **(B)**    
5.6. Add a recommended module to any semester on their current active study plan.    
    
*The system should be able to:*     
5.7. Ensure precluded modules are not recommended.    
5.8. Ensure modules that are already taken by a student are not recommended.    
5.9. Ensure list of recommended modules will not exceed 8 items to avoid visual clutter.    
5.10. Identify modules which are prerequisites of other modules based on university requirements.    
5.11. Identify modules which are a part of a particular focus area based on CS focus area requirements.    
5.12. Identify modules popular amongst students from a particular focus area by counting the number of times those modules were chosen by them.      
5.13. Indicate modules that have prerequisite modules which are still uncompleted by the student on the study plan.    
    
#### 6. User Dashboard | Graduation requirements    
*Students should be able to:*    
6.1. See the total number of MCs they have accumulated from any study plan. **(T)**    
6.2. See the total number of MCs that they still require to graduate in any study plan.**(T)**    
6.3. See how many MCs are left to complete their Core Requirements. **(B)**    
6.4. See how many MCs are left to complete their Science Requirements. **(B)**    
6.5. See how many MCs are left to complete their University Requirements. **(B)**    
6.6. See how many MCs are left to complete their Focus Area(s) Requirements. **(B)**    
6.7. See how many MCs are left to complete their UEs. **(B)**    
6.8. Check from a single list, how many MCs they have not completed yet for their Core/Science/University/Focus Area(s)/UEs requirement that are not yet completed. **(B)**    
6.9. See which year and month they will they graduate in given the current study plan. **(B)**    
6.10. Be notified with a warning if they exceeded 60 MCs for Level-1000 modules in their current study plan.    
    
*The system should be able to:*    
6.11. Verify whether a study plan can allow the student to graduate successfully in real-time.    
6.12. Give a warning that pinpoints the module which will cause a delay in graduation.**(B)**    
    
#### [Not required in MVP. Low Priority.] User Dashboard | Technical Assistance    
6.13. Students should be able to prompt the system and ask for guidance or tips in utilizing NUS Oracle functions. **(T)**    
6.14. Students should be able to report any technical difficulty that they experience in using NUS Oracle via email to the current developers of NUS Oracle. **(T)**    
    
### Study Plan Dashboard    
#### 7. Study Plan Dashboard | Management of all Study Plans    
*Students should be able to:*    
7.1. Create a new study plan.    
7.2. Duplicate a study plan by copying all of that study plan's modules over to the new study plan, so that it is more convenient for those who only need to make minor adjustments.    
7.3. Duplicate a study plan by preserving modules they have taken before and making subsequent uncompleted semesters a blank slate.    
7.4. Delete a study plan.    
7.5. Rename a study's plan title.    
7.6. Rename a study plan's description.    
7.7. Edit focus area(s) subscribed by any particular study plan so that they have the flexibility to experiment with study plans for the different CS focus areas.    
    
#### 8. Study Plan Dashboard | Viewing Study Plans    
*Students should be able to:*    
8.1. View all the modules they have selected in their 4-year CS programme in a single study plan.    
8.2. View all the past study plans they have made.    
8.3. Pin any study plan in order to set it as their default study plan.    
8.4. View the percentage of graduation criteria completed of every study plan.    
    
*System should be able to:*    
8.5. Display at least 6 of the user's study plans up front so that users can have a better comparison view of all their study plans.    
    
### 9. Imports and Shares  
*Students should be able to:*    
9.1. Share their study plan for another valid user to view by sending them a direct code to that study plan.    
9.2. Import their study plan from a valid user's study plan on NUS Oracle by inputting the direct code to that study plan into the system.    
9.3. Edit imported study plans as if it were their own without changing the study plan of the user they imported it from.    
9.4. Download their study plan as PDF format onto their computer for offline-use.    
    
*System should be able to:*    
9.5 Ensure that the direct code that is used to share study plans between users is a unique hash to represent one unique study plan.    
9.6 Ensure that the direct code that users need to type out is no more than 8 characters long to ensure that the sharing process is convenient.    
    
### 10. System Administrators    
*System administrators are the people who ensure NUS Oracle's module information and graduation requirements are up-to-date and checked by a school official.*    
    
*System administrators should be able to:*    
10.1. Log into NUS Oracle to download required service files.    
10.2. Download a .csv file that contains the graduation criteria needed for NUS Oracle to verify degree requirements for NUS Oracle to ensure that there is up-to-date graduation information.    
10.3. Download a .csv file that contains the master list of CS modules and module information (e.g. prerequisites, corequisites and preclusions) for NUS Oracle to ensure that there is up-to-date module information.    
10.4. Upload the required .csv files in 10.1 and 10.2 to NUS Oracle's specified server URL.    
10.5. Sign out of NUS Oracle.    
    
*The system should be able to:*    
10.6. Provide system administrators with a system admin account.    
10.7. Allow system administrators to log in using the given system admin account.    
10.8. Allow download of the needed .csv files (in 10.1 and 10.2) with pre-made attributes for system administrators fill in after they have logged in.    
10.9. Allow upload of .csv files (in 10.1 and 10.2) to the database only by system administrators.    
10.10. Provide a set of instructions for editing the .csv files for system administrators so that anyone without prior knowledge of the system can still contribute easily.    
***    



## Non-functional Requirements 
#### Usability
* Students should be able to input required setup data (academic year, focus area [optional], and exempted modules) within 5 minutes.     
* The User Dashboard should be viewable on a mobile device, but functionality involving editing of a study plan need not be supported.   

#### Validity
* Module information and degree requirements should be updated once every semester, for the present academic semester, to ensure information is reliable and up-to-date. 

#### Reliability
* One student account should only be allowed to log in once at a time.     
* After every user action that changes his/her study plan, the user's progress should be saved to the database, so that the user can simply continue from where he/she left off in another login session.          
(More for the admin guy?)

#### Performance
* When students add/delete/shift a module to/from their study plan, the action should have a total lag time of at most 100ms before the result of the action appears on the user interface.     

#### Security    
* Student accounts should not be allowed administrative privileges to manipulate any part of the database.
* The system should not be vulnerable to data-embedded commands that force it to manipulate the database in unintended ways, e.g. database injection attacks.   
* The system should ensure that all HTTP POST parameter values are validated against character whitelists to prevent database injection attacks.     
* The system should save all students’ personal information in the database using a salted, 1-way encryption algorithm with SHA-256 so that no text-based representation of the students’ personal information is ever stored in the database.      