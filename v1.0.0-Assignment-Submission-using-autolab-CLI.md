Please follow the instructions given below to submit labs to autolab software.

1. Open a bash shell terminal in Ubuntu 16.04 x86_64 operating system.
1. Install node.js and npm packages using the [tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) to install **node v6.x**. The node installation also installs a matching **npm** tool.
1. Install autolabcli software using the command,    
    ```shell
    $npm install -g @autolabjs/autolabcli
    ```
1. Configure git with user details.
    ```shell
    $ git config --global user.name "John Doe"
    $ git config --global user.email johndoe@example.com
    ```
    You only have to enter the user information once per system.'
1. Create a lab directory matching the lab name. For example, if you are doing _lab1_, then create a directory named _lab1_.    
    ```shell
    $mkdir -p lab1/java
    ```
1. Enter the directory.    
    ```shell
    $cd lab1
    ```
1. Initialize the directory as git repository and login to autolab system.
    ```shell
    $autolab init
    ```
    you will be asked to enter your GitLab username and password. These credentials will be securely stored in the local computer and will be valid for 120 minutes.    
1. Create a git repository with lab name.
    ```shell
    $autolab git create
    ```
    you will be asked for the name of the repository on the GitLab. Please make sure that the name entered here matches with your directory name and with the lab name on https://autolab.bits-goa.ac.in:9000.    
1. Add you code files from BlueJ/Eclipse into the _lab1/java_ directory. Please follow proper directory structure for code submissions. All java code files must follow appropriate package structure as well.
1. Commit changes to the repository.    
    ```shell
    $autolab git push
    ```
    you will be prompted for a commit message. For the benefit of your future self, give a meaningful commit message.    
1. The default submission language is `java`. If you wish, you can change programming language choice of an eval using the script    
    ```
    $ autolab prefs changelang

1. Submit for evaluation
    ```shell
    $autolab submit
    ```
1. Erase your credentials from local computer.
    ```shell
    $autolab exit
    ```
