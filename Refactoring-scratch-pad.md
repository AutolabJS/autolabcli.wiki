### Desirable Features in Descending Order

1. Update feature tests based on the logger module.

1. Implement the following commands      
    `autolabjs show status`    
    `autolabjs show score -l <lab_name>`     
    `autolabjs show score -l <lab_name> -i <student_id>`    
    `autolabjs show time`    
    `autolabjs show labs` #show active labs only    
    `autolabjs show labs -c <category>` #categories are: scheduled, active, late, expired, all    

1. Refactoring of socket.io into a wrapper module with timeouts for all socket events and also a list of allowed events for each socket event. See the [advice on use of FSM](https://github.com/AutolabJS/AutolabJS/wiki/Design-Notes#react--mvc-vs-microservices).

1. Implement the following commands for admin of autolab servers (for now main server, but autolabcli need not concern itself with the name of the autolabjs component it is interacting with.     
    `autolabjs eval bulk --list <student_list>`    

    `autolabjs lab create`    
    `autolabjs lab update`    
    `autolabjs lab delete`    

1. [isomorphic-git](https://github.com/isomorphic-git/isomorphic-git) seems like an ES2017 compatible, well-written and documented git library. Another possibility is [nodegit](http://www.nodegit.org). [nodegit](http://www.nodegit.org) is a node.js compatible wrapper for [libgit2](https://libgit2.github.com/). We can use one of these two libraries to integrate git functionality into autolabjs.    
   Another choice is to create a facade around [node-gitlab](https://github.com/node-gitlab/node-gitlab) or [python-gitlab](https://github.com/python-gitlab/python-gitlab) or [hub](https://github.com/github/hub). Interface compatibility with [hub](https://github.com/github/hub) is likely a good design decision.

1. **Refactoring of views**  so that we can swap views based on configuration.    
   * migration of validation from lib/controller to lib/model/validate
   * interface-level (object-level) compatibility between the views
   * dependency injection of view into view controller
       * Right number of view objects -- not one global view, or not too many small view objects

1. Exception handling for all commands
   * validation of JSON files (prefs, labs, course etc) using validator. We can also use [joi](https://github.com/hapijs/joi) which only does JSON validation, but that's adding one more dependency along with the existing generic  [validator](https://www.npmjs.com/package/validator).

1. Change from CommonJS modules to [ES6 modules](http://exploringjs.com/es6/ch_modules.html) with the help of [esm](https://github.com/standard-things/esm). For a project that utilizes ES6 modules well, see [moment](https://github.com/moment/moment/tree/develop/src). Also see a [tutorial](https://medium.com/computed-comparisons/commonjs-vs-amd-vs-requirejs-vs-es6-modules-2e814b114a0b).

1. Extend eval command to show **long** evaluation logs.    
    `autolabjs eval [-l <lab_name> --lang <language>]`    
   The evaluation log can also be saved as `username_labname_language_eval.log` along side other log files. Since the evaluation logs are going to be long, we can ask the user before displaying the logs. Optionally, the logs can be displayed using `exec("cat username_labname_language_eval.log | less")`.

1. Application working both as a standalone cli and also as a library-level dependency

1. Implement the following commands      
    `autolabjs eval team --list <student_team_csv>`    

1. Piggyback on [executionnodes](https://github.com/AutolabJS/executionnodes) to offer an unofficial, local execution of test cases. For this to work, we need a potentially encrypted instructor solutions that can be uploaded on course website and downloaded by the students.    
   If we are able to do this, the load on the AutolabJS server system goes down significantly.

### Completed Features
1. Filter sensitive output from stdout and stderr of console.

1. Generate proper error conditions. [see issue #27](https://github.com/AutolabJS/autolabcli/issues/27).

1. Sequence diagram for autolabcli application. Update on [this](https://github.com/AutolabJS/autolabcli/wiki/Call-graphs-autolabcli-ng) page.

1. `autolabjs init` must handle the password containing special characters. [see issue #32](https://github.com/AutolabJS/autolabcli/issues/32).

1. Debug messages sent to log manager by [Winston logger](https://github.com/winstonjs/winston).

1. package (Module dependency) diagram for autolabcli application. Update on [this](https://github.com/AutolabJS/autolabcli/wiki/AutolabcliNG) page.

1. Refactor long unit and integration tests.

1. Add / move validation to controllers.



### References ###

1. [mastering cli apps](http://michaelbrooks.ca/deck/jsconf2013/#/)    
1. [Mocking stdin and stdout in node](http://robawilkinson.github.io/2015/06/20/mocking-stdin-stdout-in-node/)    
1. [Modular code structure in vorpal.js](https://stackoverflow.com/questions/38261365/how-to-separate-commands-into-files-vorpal-js)    
