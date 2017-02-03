# Architecture
In this page, you will find NUS Oracle's architecture diagram and component diagrams. The architecture diagrams will give you a large overview of how the database, business logic and web framework are designed. The component diagrams in the next section of this page will then allow you to zoom into the functionalities of each component in the architecture.

[[https://github.com/nus-mtp/nus-oracle/blob/master/wiki/images/Architecture_component_diagrams/Architecture_diagram.png|alt=Architecture Diagram]]

Our application uses Meteor + ReactJS framework which has a Minimongo client-side database and a MongoDB server-side database. The red components you see in our architecture diagram above refer to components that utilize Meteor functions and the blue components represent our business-side application logic that is independent of the Meteor framework.

***
# Component Diagrams
### Profile Component

### Logic Controller Component

### Module Searcher Component

### Module Validity Checker Component

### Grad Checker Component

### Recommendation Component

### Database Handler Component

### Admin Data Controller Component

### Admin Data Parser Component

### External API adaptor Component

### Database conversion Component

### Planner export Component