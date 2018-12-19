### Autolabcli-ng

1. ~~Filter sensitive output from stdout and stderr of console.~~

1. ~~Generate proper error conditions. [see issue #27](https://github.com/AutolabJS/autolabcli/issues/27).~~

1. ~~Sequence diagram for autolabcli application. Update on [this](https://github.com/AutolabJS/autolabcli/wiki/Call-graphs-autolabcli-ng) page.~~

1. ~~`autolabjs init` must handle the password containing special characters. [see issue #32](https://github.com/AutolabJS/autolabcli/issues/32).~~

1. ~~Debug messages sent to log manager by [Winston logger](https://github.com/winstonjs/winston).~~

1. ~~package (Module dependency) diagram for autolabcli application. Update on [this](https://github.com/AutolabJS/autolabcli/wiki/AutolabcliNG) page.~~

1. ~~Refactor long unit and integration tests.~~

1. Add / move validation to controllers.

1. Update feature tests based on the logger module.

1. Extend eval command to show the evaluation log.    
    `autolabjs eval [-l <lab_name> --lang <language>]`    
   The evaluation log can also be saved as `username_labname_language_eval.log` along side other log files. Since the evaluation logs are going to be long, we can ask the user before displaying the logs. Optionally, the logs can be displayed using `exec("cat username_labname_language_eval.log | less")`.

1. Refactoring of socket.io into a wrapper module with timeouts for all socket events and also a list of allowed events for each socket event.

1. Implement the following commands for admin of autolab servers (for now main server, but autolabcli need not concern itself with the name of the autolabjs component it is interacting with.     
    `autolabjs eval bulk --list <student_list>`    

    `autolabjs init admin --ms`    

    `autolabjs lab create`    
    `autolabjs lab update`    
    `autolabjs lab delete`    

1. Implement the following commands      
    `autolabjs show labs` #show active labs only    
    `autolabjs show labs -c <category>` #categories are: scheduled, active, late, expired, all    
    `autolabjs show score -l <lab_name>`     
    `autolabjs show score -l <lab_name> -i <student_id>`    
    `autolabjs show time`    
    `autolabjs show status`    

1. [isomorphic-git](https://github.com/isomorphic-git/isomorphic-git) seems like an ES2017 compatible, well-written and documented git library. Another possibility is [nodegit](http://www.nodegit.org). [nodegit](http://www.nodegit.org) is a node.js compatible wrapper for [libgit2](https://libgit2.github.com/). We can use one of these two libraries to integrate git functionality into autolabjs.

1. Exception handling for all commands.

1. Implement the following commands      
    `autolabjs eval team --list <student_team_csv>`    
    `autolabjs admin restart -s <service_name>`      
    `autolabjs admin stats -s <service_name>`      
    `autolabjs admin logs -s <service_name>`      
    `autolabjs admin install -f`      
    `autolabjs admin install --check` #deployment checks      
    `autolabjs admin uninstall`      
    `autolabjs admin update`      
    `autolabjs admin docker pull`      
    `autolabjs admin docker load`      
    `autolabjs admin docker pull`      
    `autolabjs admin docker build -c <component_name>`      

    `autolabjs init admin --gitlab`   #logs into the gitlab as admin    


### References ###

1. [mastering cli apps](http://michaelbrooks.ca/deck/jsconf2013/#/)    
1. [Mocking stdin and stdout in node](http://robawilkinson.github.io/2015/06/20/mocking-stdin-stdout-in-node/)    
1. [Modular code structure in vorpal.js](https://stackoverflow.com/questions/38261365/how-to-separate-commands-into-files-vorpal-js)    
