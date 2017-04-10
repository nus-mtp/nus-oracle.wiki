## Abuser Stories
1. As a hacker, I want to login to another account by attempting all possible passwords `Addressed by SM 1`
2. As a hacker, I want the rights to the administrator that has access to all the users’ data from the system `Addressed by SM 2`
3. As a hacker, I want the rights to the administrator to allow and remove other users from the system  `Addressed by SM 2`
4. As a hacker, I want the rights to the administrator to allow and remove other users as administrators `Addressed by SM 2`
5. As a hacker, I can inject scripts for personal gain. `Addressed by SM 3`
6. As a hacker, I want to retrieve every users’ NUS email for personal gain. `Addressed by SM 3`
7. As a user, I can see what looks like the relative to my study plans in the URL, so I change it to another number to see what will happen. `Addressed by SM 4`
8. As a user, I can paste codes of various languages into any possible text field, so that I can see any possible outcome. `Addressed by SM 3`

### Security Measures (SM)
1. Limited amount of attempts are given to users before their password will require a reset via email.
2. Additional security measures is needed to ensure that it is a valid administrator user.
3. Meteor and MongoDB have been used to code our program. MongoDB builds a BSON object, not a string. This stops traditional SQL injections. Meteor does not use cookies as well.
4. Meteor Accounts package that we used to handle user authentication prevents unauthorized users from accessing other users' data.