# Architecture
In this page, you will find NUS Oracle's architecture diagram and component diagrams. The architecture diagrams will give you a large overview of how the database, business logic and web framework are designed. The component diagrams in the next section of this page will then allow you to zoom into the functionalities of each component in the architecture.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Architecture_diagram.png|alt=Architecture Diagram]]

Our application uses Meteor + ReactJS framework which has a Minimongo client-side database and a MongoDB server-side database.  
* The components with no fill refer to the UI templates written in React Javascript.  
* The red components refer to components that utilize Meteor Javascript functions.  
* The blue components represent our business-side application logic that is independent of the Meteor framework written in * pure Javascript.  
* The black components represent our external logic that might need to be written in a different coding language.  

***
# Component Diagrams
### Profile Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Profile_Component.png|alt=Profile Component]]

### Student Logic Controller Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Student_Logic_Controller_Component.png|alt=Student Logic Controller Component]]

### Module Searcher Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Module_Searcher_Component.png|alt=Module Searcher Component]]

### Module Validity Checker Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Module_Validity_Checker_Component.png|alt=Module Validity Checker Component]]

### Grad Checker Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Grad_Checker_Component.png|alt=Grad Checker Component]]

### Recommendation Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Recommendation_Component.png|alt=Recommendation Component]]

### Database Handler Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Database_Handler_Component.png|alt=Database Handler Component]]

### Admin Data Controller Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Admin_Data_Controller_Component.png|alt=Admin Data Controller Component]]

### Admin Data Parser Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Admin_Data_Parser_Component.png|alt=Admin Data Parser Component]]

### External API adaptor Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/External_API_Adaptor_Component.png|alt=External API Adaptor Component]]

### Database conversion Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Database_Conversion_Component.png|alt=Database Conversion Component]]

### Planner export Component
[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Planner_Export_Component.png|alt=Planner Export Component]]