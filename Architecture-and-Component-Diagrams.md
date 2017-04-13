# Architecture
In this page, you will find NUS Oracle's architecture diagram and component diagrams. The architecture diagrams will give you a large overview of how the database, business logic and web framework are designed. The component diagrams in the next section of this page will then allow you to zoom into the functionalities of each component.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Architecture_diagram.png|alt=Architecture Diagram]]

Our application uses Meteor + ReactJS framework which has a Minimongo client-side database and a MongoDB server-side database.  
* The components with no fill refer to the UI templates written in React Javascript.  
* The red components refer to components that utilize Meteor Javascript functions.  
* The blue components represent our business-side application logic that is independent of the Meteor framework written in  pure Javascript.  
* The black components represent our external logic that may be written in a coding language besides Javascript.  

***
# Component Diagrams
### Profile Component
This component manages the user accounts in NUS Oracle. It handles validation of user information and communicates with the database to store user account information.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Profile_Component.png|alt=Profile Component]]

### UI Student View Component
This is UI's component hierarchy diagram. Our Student View component manages the entire front-end of NUS Oracle and we made it using the ReactJS library. If you are a seasoned ReactJS developer, you will be able to find this simple component hierarchy diagram useful for getting an understanding of how the React components were organized.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/UI_Component_Hierarchy.png|alt=Student ]]

### Student Logic Controller Component
This is the brain of NUS Oracle - it manages all the logical functions of NUS Oracle, as specified in the Functional Requirements. Basic CRUD functions are handled by Meteor functions, while all module searches, module validity, graduation checks and recommendations are powered by our student application logic that is independent of the Meteor framework.  

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Student_Logic_Controller_Component.png|alt=Student Logic Controller Component]]

### Module Searcher Component
This component handles the search functionalities of NUS Oracle by breaking down the user's module search input into a computable format and retrieving the module from the master list of modules from the database. 

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Module_Searcher_Component.png|alt=Module Searcher Component]]

### Module Validity Checker Component
The validity of a module can be defined in terms of its prerequisites, preclusions, co-requisites and whether it is available in the current semester (mounting plan). This component ensures that when a module validity check is performed, the different requirements for a particular module will be validated against the relevant data structures we have built in the student application logic.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Module_Validity_Checker_Component.png|alt=Module Validity Checker Component]]

### Grad Checker Component
The status of whether a student is able to graduate or not is validated in this component. Here, we will check for core, focus area, UE and university requirements with our graduation tree data structure in the student application logic and also the database. 

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Grad_Checker_Component.png|alt=Grad Checker Component]]

### Recommendation Component
There are 2 main considerations when suggesting module recommendations for students, that is, their core requirements and their focus area(s). This component ensures that module recommendations are relevant and important by performing checks to module validity (prerequisites, preclusions, co-requisites, mounting plan) and whether the student can graduate or not.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Recommendation_Component.png|alt=Recommendation Component]]

### Database Handler Component
Since our database contains many different kinds of student/module/study plan data and will inevitably handle many different types of requests, we have further decomposed our database component into sub-components that will handle the different data formats.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Database_Handler_Component.png|alt=Database Handler Component]]

### Admin Data Controller Component
Our system administrators will be able to download and upload database files that NUS Oracle will use as a source of truth for graduation criteria and the CS mounting plan. This component handles those requests and parses the format used by admin personnel into a format NUS Oracle can understand.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Admin_Data_Controller_Component.png|alt=Admin Data Controller Component]]

### Admin Data Parser Component
This component ensures that the right format is being converted into either the graduation requirement or mounting plan data structures in when adminstrators are uploading them to NUS Oracle. However, for downloads, administrators may simply download the files that they have uploaded directly from the MongoDB database, hence there is no need for data conversion here.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Admin_Data_Parser_Component.png|alt=Admin Data Parser Component]]

### External API adaptor Component
Any other information extracted from the use of third-party APIs will be handled in this component, so that the required information is stored into the MongoDB database in the format of our data structures.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/External_API_Adaptor_Component.png|alt=External API Adaptor Component]]

### Database conversion Component
This component is reserved for us to handle exposing our database as a MySQL database with its own API so that other projects may connect with us.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/UI_Component_Hierarchy.png|alt=Database Conversion Component]]

### Planner export Component
Students users of NUS Oracle may export their study plans as a JSON format. As written in our functional requirements, the exported JSON file may be loaded into NUS Oracle by other students so their study plans can be shared with each other.
  
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Planner_Export_Component.png|alt=Planner Export Component]]