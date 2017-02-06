## Abuser Stories
1. As a hacker, I want to login to another account by attempting all possible passwords `Addressed by SM 1`
2. As a hacker, I want the rights to the administrator that has access to all the users’ data from the system `Addressed by SM 2`
3. As a hacker, I want the rights to the administrator to manipulate existing data of existing users (password, username, academic details) to confuse other administrators and users. `Addressed by SM 3`
4. As a hacker, I want the rights to the administrator to allow and remove other users from the system  `Addressed by SM 3`
5. As a hacker, I want the rights to the administrator to allow and remove other users as administrators `Addressed by SM 4`
6. As a hacker, I can inject scripts for personal gain. `Addressed by SM 5`
7. As a hacker, I want to retrieve every users’ NUS email for personal gain. 
8. As a hacker, I want to create bots to create fake accounts `Addressed by SM 6`
9. As a user, I see what looks like my account number in the URL, so I change it to another number to see what will happen. `Addressed by SM 7`
10. As a user, I can paste codes of various languages into any possible text field, so that I can see any possible outcome. `Addressed by SM 8`

### Security Measures (SM)
1. Limited amount of attempts are given to users before their password will require a reset via email
2. Additional security measures is needed to ensure that it is a valid administrator user
3. Administrators will not be given the rights to do so. They are only allowed to withdraw users from the actual statistical report.
4. Additional verification is needed on both parties to do so
5. Meteor and MongoDB have been used to code our program. MongoDB builds a BSON object, not a string. This stops traditional SQL injections. Meteor does not use cookies as well.
6. Captcha can be used to prevent bots
7. Proper html encryption should be used to prevent users from accessing private URLS.
8. Tag stripping could be used for text input