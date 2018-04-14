### Autolabcli-ng
1. On `autolabjs exit`, wipe out the gitlab credentials.
1. Implement the following commands      
    `autolabjs show labs` #show active labs only    
    `autolabjs show labs -c <category>` #categories are: scheduled, active, late, expired, all    
    `autolabjs show score -l <lab_name>`     
    `autolabjs show score -l <lab_name> -i <student_id>`    
    `autolabjs show time`    
    `autolabjs show status`    
    
    `autolabjs eval bulk --list <student_list>`    
    `autolabjs lab create`    
    `autolabjs lab update`    
    `autolabjs lab delete`    
    `autolabjs admin restart -s <service_name>`      
    `autolabjs admin stats -s <service_name>`      
    `autolabjs admin logs -s <service_name>`      
    `autolabjs admin install -f`      
    `autolabjs admin uninstall`      
    `autolabjs admin update`      




### Old List

1. package (Module dependency) diagram for autolabcli application.

1. Choose the ES2016 programming language style and constructs for new code.

1. We will use caporal.js. Sebastin Santy is looking into making a choice. As per Sebastin Santy, the advantages of caporal.js over commander.js are:
    1. Caporal more documented with good documentation.
    2. Is more open with their code quality and coverage.
    3. There are many features in caporal like Typo suggestion and tab support
    4. Caporal was made even with the existence of commander, which gives a hint that commander might have some less features.
    5. Also, after taking a quick look at package.json, I feel that commander is probably coded bottom up whereas caporal is built upon many known-libraries, some of which we are also using.
    6. Supporting the above statement, the caporal structure seems to fit our existing codebase because of the similarities in the libraries.


1. Debug messages sent to log manager by [Winston logger](https://github.com/winstonjs/winston). Caporal already has winston embedded in it. Make use of it.

1. Lines 36-65 of [index.js](https://github.com/AutolabJS/autolabcli/blob/master/index.js) can be cleaned up using a <string,call-back-fn> map.

1. Configuration file to be maintained separately. Username and password can be part of the configuration file too. Default configuration file to exist for the installation. User defined parameters can override the values of the default configuration file.

1. JS coding style examples. [caporal](https://github.com/mattallty/Caporal.js/tree/master/lib), [commander](https://github.com/tj/commander.js/blob/master/index.js). Use caporal.js for autolabcli. 

1. Modular coding structure to be implented during refactoring. The suggested structure is:
   ```shell
    lib/ 
      model/                    ---> contains the code for doing the actual work (programming logic / model). Modules in cli/ import the corresponding model function objects and puts them in action part of caporal.js
        init.js                 ---> initialize local settings including saving username and passwords
        git.js                  ---> wrapper around JS git-client to help autolabcli interact with GitLab
        help.js                 ---> display autolabcli help (not needed once migration to caporal.js is complete) 
        rev.js                  ---> removes local stored settings including saving username and passwords; should be merged into init.js
        submit.js               ---> make a submission request to AutolabJS main server using socket.io library

      cli/                      ---> contains the code for doing the user interaction (uses caporal.js)
        init.js                 ---> init, changehost and exit commands
        git.js                  ---> all git related commands
        submit.js               ---> all commands that help interact with main server
      (each of the modules in cli/ export an object with add(program) method that adds all the required commands to the incoming program object and returns the program object.) 

    index.js                    ---> imports the required modules from cli/ and invokes them one after another to create all the commands

    test/
      test.js                   ---> functional tests on index.js
      data/                     ---> data / files required for running the tests
      lib/ 
        model/                  ---> directory for tests on lib/model
          init.js
          git.js
          help.js
          rev.js
          submit.js

        cli/                      ---> directory for tests on lib/cli
          init.js
          git.js
          submit.js

   ```
    (Ref: inspiration for this modularity is a similar code structuring used by vorpal.js as explained in [this stackoverflow answer](https://stackoverflow.com/questions/38261365/how-to-separate-commands-into-files-vorpal-js))    

    The test directories mirror the code structure in the spirit of TDD.    

1. Filter sensitive output from stdout and stderr of console.

1. Give helpful warnings about executing autolabcli from improperly configured directory. Give a suggestion with information about initialised directory and the current directory.

1. Exception handling for all commands.

1. `autolab submit` command does not work properly under expected error conditions. [see issue #27](https://github.com/AutolabJS/autolabcli/issues/27).

1. `autolab init` does not login properly when the password contains special characters. [see issue #32](https://github.com/AutolabJS/autolabcli/issues/32).

1. `autolab submit` does not give a safe, meaningful prompt when users are not in the correct directory. We need to solve this problem.

1. `autolab submit` also does not complain about invalid git configuration.[see issue #33](https://github.com/AutolabJS/autolabcli/issues/33).

### References ###

1. [mastering cli apps](http://michaelbrooks.ca/deck/jsconf2013/#/)    
1. [Mocking stdin and stdout in node](http://robawilkinson.github.io/2015/06/20/mocking-stdin-stdout-in-node/)    