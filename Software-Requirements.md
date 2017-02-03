# Table Of Contents      
**General**      
[Project Goal](#project-goal)      
[Requirements Gathering Process](#requirements-gathering-process)      
[Glossary](#glossary)      
      
**Functional Requirements**      
1. [For New Users](#1-for-new-users)      
2. [Initial Setup](#2-initial-setup-of-required-user-information-before-using-nus-oracle)      
3. [User Dashboard - Basic and Advanced functions](#3-user-dashboard--basic-functions)      
4. [User Dashboard - Display of module details in planner](#4-user-dashboard--display-of-modules-in-planner)      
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
| The system administrator          | NUS SoC official in-charge of ensuring module info and grad requirements are updated for all users/students   |      
| Academic cohort       | Defined as the year in which a student first matriculated into NUS (eg. AY14/15 would mean he or she follows the AY14/15 graduation requirements) |      
| Exemption list        | Defined as a list that contains all modules a student is not required to take and not converted to UEs.  |      
| Waived list        | Defined as a list that contains all modules a student is not required to take but have to be converted to UEs. |      
| Completed list        | Defined as a list that contains all modules a student have completed before entering NUS in Year 1 Semester 1.  |      
| Active study plan    | Refers to a student’s current active study plan - the one that he/she has last edited  |      
| Invalid modules    | Refers to modules which are not offered in the current mounting plan AND/OR prerequisites/corequisites not fulfilled|      
      
      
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
1.7. Prompt user to recover password if they made more than 5 guesses.      
      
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
2.2. Select whether they are from Polytechnic or JC or others.      
      
*JC Students should be able to:*      
2.3. Select JC subjects that they completed during their A-levels.      
2.4. View the NUS modules that they are waived from based on selected JC subjects before confirmation.      
2.5. Select NUS Module(s) that they have completed/exempted already.      
      
*Poly Students should be able to:*      
2.6. Select their Polytechnic Diploma from the list of NUS approved polytechnics.      
2.7. Select NUS Module(s) that they have completed/exempted already.      
2.8. View the NUS modules that they are exempted from based on their diploma.      
2.9. Select a starting study plan template from a list which includes:      
---- i. A blank plan where the students can start from scratch.      
---- ii. A partially filled plan with only CS core modules.      
---- iii. Any of the suggested study plans for the various focus area tracks provided by UG Office website.      
      
*System should be able to do the following:*      
2.10. Give a warning if the student:      
---- i. Did not input their academic cohort.      
---- ii. Did not input whether they were from JC or Poly or others.      
2.11. Add a student's exempted modules MCs to the number of MCs they currently have.      
      
###  User Dashboard      
#### 3. User Dashboard | Basic functions      
*Students should be able to:*      
3.1. Be immediately directed to their active study plan, if they are newly signed up users.      
3.2. Be directed to their active study plan, if they are return users, immediately when they login.      
3.3. Add modules to any semester in their study plan.      
3.4. Delete modules in any semester in their study plan.      
3.5. Shift one module from one semester to another in their study plan.      
      
*The system should be able to:*      
3.6. Allow students to add unavailable modules into any semester of a study plan but ensure that it is clear that the module is an invalid entry in the study plan.      
3.7. Prevent students from adding precluded modules so that it is clear to them that they cannot take that module anymore. (e.g. A student who completed CS1010 cannot add CS1010J or CS1010E to their study plan)      
3.8. Prevent students from adding identical modules so that it is clear to them that they cannot take that module anymore. (e.g. A student cannot add CS1010 if they already have it in their study plan)      
3.9. Track the student’s active study plan so that the student can be immediately directed to that particular study plan, as stated in (3.1).      
      
#### User Dashboard | Advanced functions      
*Students should be able to:*      
3.10. Add a module to their wishlist so that even if that module cannot be added to their current study plan in the current semester, it can help them decide whether or not to add that module into another study plan in the future.      
3.11. Toggle a module active/inactive in their study plan so they can add "temporary" modules they wish to consider. (e.g. placing CS3241 and CS3216 in the same semester but toggle one of them inactive).      
3.12. Drag and drop modules to move them between semester module lists.      
3.13. Select multiple modules in a semester to batch drag and drop.      
3.14. Select options to automatically shift any module that does not fulfil the module requirements to the next earliest semester.      
      
#### 4. User Dashboard | Display of modules in planner      
*Students should be able to:*      
4.1. View module details of any selected module, e.g. description, number of MCs, prerequisites, preclusions.      
4.2. View whether a module is not offered anymore in any particular semester.      
4.3. Select an option to display reasons why the module is indicated invalid. (e.g. if the selected module is not offered in the current semester.)      
      
*The system should be able to: *      
4.4. Count how many students are planning to take a module based on the number of students who selected it in their default study plan.      
4.5. Indicate invalid modules clearly with a font/color styling distinct from all other text in the study plan.      
4.6. Indicate toggled modules clearly with a font/color styling distinct from all other text      
4.7. Indicate subsequent level-1000 modules clearly with a font/color styling distinct from all other text if they exceeded 60 MCs for Level-1000 modules in their current study plan.      
      
#### 5. User Dashboard | Recommended Modules      
*Students should be able to:*      
5.1. View the list of recommended modules on their User Dashboard.      
5.2. View the module code and title of recommended modules in the list of recommended modules.      
5.3. View the Academic Year and Semester a recommended module is offered in.       
5.4. View more advanced modules based on the prerequisite modules they have already taken (E.g. A student who took CS1010 in the previous semester should see CS1020 on his/her list of recommended modules).      
5.5. View popular modules that other students in the same focus area chose in the list of recommended modules.       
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
6.1. See the total number of MCs they have accumulated from any study plan.       
6.2. See the total number of MCs that they still require to graduate in any study plan.      
6.3. See what requirements are left to complete their Core Requirements.       
6.4. See what requirements are left to complete their Science Requirements.       
6.5. See what requirements are left to complete their University Requirements.       
6.6. See what requirements are left to complete their Focus Area(s) Requirements.       
6.7. See number of UEs are left to fulfill requirement       
6.8. Check from a single list, how many MCs they have not completed yet for their Core/Science/University/Focus Area(s)/UEs requirements.       
6.9. See the percentage of graduation criteria completed of every study plan.      
      
*The system should be able to:*      
6.10. Verify whether a study plan can allow the student to graduate successfully in real-time.      
6.11. Give a warning that pinpoints the module which will cause a delay in graduation.      
      
#### [Not required in MVP. Low Priority.] User Dashboard | Technical Assistance      
6.12. Students should be able to prompt the system and ask for guidance or tips in utilizing NUS Oracle functions.       
6.13. Students should be able to report any technical difficulty that they experience in using NUS Oracle via email to the current developers of NUS Oracle.       
      
### Study Plan Dashboard      
#### 7. Study Plan Dashboard | Management of all Study Plans      
*Students should be able to:*      
7.1. Create a new blank study plan.      
7.2. Duplicate a study plan by copying all of a selected study plan's modules over to the new study plan.      
7.3. Delete a study plan.      
7.4. Rename a study's plan title.      
7.5. Edit focus area(s) subscribed by any particular study plan so that they have the flexibility to experiment with study plans for the different CS focus areas.      
      
#### 8. Study Plan Dashboard | Viewing Study Plans      
*Students should be able to:*      
8.1. View all the modules they have selected in their 4-year CS programme in a single study plan.      
8.2. View all the study plans they have made.      
8.3. Have a folder hierarchy system of study plans.      
      
### 9. Imports and Shares      
*Students should be able to:*      
9.1. Export/Import a study plan. (e.g. JSON or txt)      
9.2. Edit imported study plans as if it were their own without changing the study plan of the user they imported it from.      
9.3. Download their study plan as PDF format onto their computer for offline-use.      
      
### 10. System Administrators      
*System administrators* are NUS School of Computing officials who ensure that NUS Oracle's graduation requirement and modules mounting plan are correct and up-to-date.      
      
*Required files in this section refer to:*      
* CS Graduation Criteria.      
* CS Mounting Plan for the current and next academic year.      
      
*System administrators should be able to:*      
10.1. Log into NUS Oracle.      
10.2. Download each of the required files from NUS Oracle.      
10.3. Upload a each of the required files onto NUS Oracle.      
so that NUS Oracle will have up-to-date graduation and module information.      
10.4. View the list of required files that they have uploaded on NUS Oracle.      
10.5. View the date a file was uploaded.      
10.6. View the time a file was uploaded.      
10.7. Sign out of NUS Oracle.      
      
*The system should be able to:*      
**Required files refers to: graduation criteria, module information and mounting plan files**      
10.6. Provide system administrators with a system admin account.      
10.7. Allow system administrators to log in using the given system admin account.      
10.8. Allow system administrators to download sample required files with pre-made fields when they first log in.      
10.9. Allow upload of each of the individual required files to NUS Oracle.      
      
10.10. Provide a set of README instructions for editing the required files so that anyone without prior knowledge can still contribute easily.      
***      
      
      
      
## Non-functional Requirements      
#### Usability      
* Students should be able to input required initial setup data (e.g. academic cohort and exempted modules) within 5 minutes.      
* The User Dashboard should be viewable on a mobile device, but functionality involving editing of a study plan need not be supported.      
      
#### Validity      
* Module information and degree requirements should be updated once every semester, for the current academic semester, to ensure information is reliable and up-to-date.      
      
#### Reliability      
* One student account should only be allowed to log in once per browser session.      
* After every user action that changes his/her study plan, the user's progress should be saved to the database, so that the user can simply continue from where he/she left off in another login session.      
      
#### Performance      
* When students add/delete/shift a module to/from their study plan, the action should have a total lag time of at most 100ms before the result of the action appears on the user interface.      
      
#### Security      
* Student accounts should not be allowed administrative privileges to manipulate any part of the database.      
* The system should not be vulnerable to data-embedded commands that force it to manipulate the database in unintended ways, e.g. database injection attacks.      
* The system should ensure that all HTTP POST parameter values are validated against character whitelists to prevent database injection attacks.      
* The system should save all students’ passwords in the database using a salted, 1-way encryption algorithm with SHA-256, so that no text-based representation of the passwords are ever stored.      
