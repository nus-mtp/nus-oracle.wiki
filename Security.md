## Penetration Testing Evaluation
Security penetration Testing is done in 2 ways, one is through the ZAP, and the other one is by reading through discussion and articles which lead to some manual test and observation. The latter is done to take a closer inspection at potential noSQL injsection.
 
## ZAP
Penetration done by ZAP application is done locally by allowing the application to crawl the web app and observe the user’s activity to attempt to understand the targeted web app. Attack is done by launching ‘Active Attack’ from the ZAP app. The following are the result of the testing:

***

### ClickJacking Attack Vulnerability

***

**ZAP Description:** ‘X-Frame-Options header is not included in the HTTP response to protect against 'ClickJacking' attacks.’

**Potential Solution:** 
- Make use of browser-policy package to control content loaded to the app, framing options, and possible action within the page.

***

### XSS Attack Vulnerability

***

**ZAP Description:** ‘Web Browser XSS Protection is not enabled, or is disabled by the configuration of the 'X-XSS-Protection' HTTP response header on the web server’

**Potential Solution:** 
- Browser-Policy package also provides defense mechanic to allow/forbid contents type loaded in the application. Preventing inline script can help us avoid script injection. However, this means our app have to be inline script free.   
- User input sanitization on the client side to prevent any potential HTML element injection. 

***

### Possible SQL-injection

***

This should be a false positive since our application does not make use of SQL. 

***

### MIME-sniffing Vulnerability

***

**ZAP Description:** 'The Anti-MIME-Sniffing header X-Content-Type-Options was not set to 'nosniff'. This allows older versions of Internet Explorer and Chrome to perform MIME-sniffing on the response body, potentially causing the response body to be interpreted and displayed as a content type other than the declared content type. Current (early 2014) and legacy versions of Firefox will use the declared content type (if one is set), rather than performing MIME-sniffing'

**Potential Solution:** 
- Set Header X-Content-Type-Options to ‘nosniff’.

***

## NoSQL injection Vulnerability 

Three sources are used for this particular section 

- [Meteor Security Guideline Page](https://guide.meteor.com/security.html) 
- [Hacking Meteor.js](https://www.youtube.com/watch?v=tKuFYD-rrCM)
- [SANS penetration Testing | Mining meteor](https://pen-testing.sans.org/blog/2016/12/06/mining-meteor)

With regards to possibility in NoSQL injection threat, the three sources mentioned the same thing that the vulnerability stems from the Data Distribution Protocol(DDP) that is utilized by Meteor.js 

Meteor exposed the data through the publication-subscription method. According to the SANS penetration testing, it is possible to expose the name of subscription and publication through external tool. When the name is known, it is possible to recall the subscription method and, hence, republish the information. At the moment it is unknown if this process can be avoided.

If the subscription-publication method is not handled correctly, especially for subscription that accept input parameter, it is possible for the malicious user to abuse the subscription system. This is done by calling the subscription method call through the browser console and providing additional line in form of MongoDB additional query parameter that might result in exposure of more private information.

`Meteor.subscribe('list', {$gt: ''})`

Shown above is sample injection through subscription from the SANS page, `{$gt: ''}` is MongoDB query tag that willfetch document that has value of an attribute greater than empty string. this might result in more information to be fetched than intended

Performing the same steps as mentioned in the SANS penetration testing, while it displays all of our publication name, we found out that to our best knowledge that noSQL injection through subscription is not possible. This is done by preventing any parameter input for our subscription call,as seen below. 

`Meteor.subscribe('list')`

However, it is still possible that similar NoSQL injection still be done through our function call when user is using our app’s feature. Hence, we are still required to do more thorough input sanitizing by performing input type checking and more rigorous testing.  

