
Submission script does the following:

1. caches the credentials of the user
1. commits local changes with user provided commit message
1. commits to remote repository using multiple remotes feature of git
1. executes ajax request to webapp front end for evaluation
1. execution node pulls commit from gitlab and evaluates
1. score and logs are committed to eval/ directory of gitlab repo
1. latest commit is pulled from gitlab remote; thus logs become available to user
1. ajax reply is shown to user in nice format

At present, the execution nodes does not commit the **results/** directory to gitlab. But it easily can. In the above listed workflow, that is the only missing step.    


#### references ####
hub @ github - similar goals [code](https://github.com/github/hub), [docs](https://hub.github.com/hub.1.html)    
CS50 approach - [Ruby RPM](http://mirror.cs50.net/submit50/), [Shell script](https://github.com/cs50/submit50)    
[Similar work](https://www.sitepoint.com/javascript-command-line-interface-cli-node-js/) by Lukas White    



