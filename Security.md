## Penetration Testing Evaluation
Security penetration Testing is done in 2 ways, one is through the ZAP, and the other one is by reading through discussion and articles which lead to some manual test and observation. The latter is done to take a closer inspection at potential noSQL injsection.
 
### ZAP
Penetration done by ZAP application is done locally by allowing the application to crawl the web app and observe the user’s activity to attempt to understand the targeted web app. Attack is done by launching ‘Active Attack’ from the ZAP app. The following are the result of the testing:

**ClickJacking Attack Vulnerability**

___X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.___
