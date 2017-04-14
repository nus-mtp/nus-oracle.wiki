# Performance

## Issues Identified

There were 3 issues identified related to performance throughout the project.

* Searching was slow and sluggish because modules were searched with regex inside the database
* Graduation checker has a perceivable lag time due to slow calculation
  * Using Safari's web inspector with the Timelines tab to record the time taken for the graduation checker to run , it takes about 2 seconds for the script to complete its the algorithm after switching tabs or when adding a new module when calculating the graduation checker
* Based on Google’s PageSpeed benchmark, we received a score of 81/100. This is mainly due to javascript block other resources from loading.

## Solutions
* Searching was improved by pre-loading all 7000 modules from a json file inside our public repository. By doing this, search-controller does a search from a local variable rather than doing a find() inside the database. This improved performance by at least 2s per module search

## Future performance improvements
* Graduation checker’s algorithm will need to be improved by reducing the number of loops required for graduation checker.




