## Penetration Testing Evaluation
Security penetration Testing is done in 2 ways, one is through the ZAP, and the other one is by reading through discussion and articles which lead to some manual test and observation. The latter is done to take a closer inspection at potential noSQL injsection.
 
### ZAP
Penetration done by ZAP application is done locally by allowing the application to crawl the web app and observe the user’s activity to attempt to understand the targeted web app. Attack is done by launching ‘Active Attack’ from the ZAP app. The following are the result of the testing:


**ClickJacking Attack Vulnerability**

ZAP Description : ‘X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.’

Potential Solution : Make use of browser-policy package to control content loaded to the app, framing options, and possible action within the page.

**XSS Attack Vulnerability**

ZAP Description : ‘Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server’

Potential Solution : 
- Browser-Policy package also provides defend mechanic to allow/forbid contents type loaded in the application. Preventing inline script can help us avoid script injection. However, this means our app have to be inline script free.   
- User input sanitization on the client side to prevent any potential HTML element injection. 

**Possible SQL-injection**

This should be a false positive since our application does not make use of SQL. 

**MIME-sniffing Vulnerability**

ZAP Description: 'The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing'

Potential Solution: 
- Set Header X-Content-Type-Options to ‘nosniff’.