Please follow the instructions given below to submit labs to AutolabJS.

1. Open a bash shell terminal in your linux operating system.
1. Install node.js and npm packages using the [tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04) to install **node v8.x**. The node installation also installs a matching **npm** tool. Please note that the version of nodejs must be **8.0 or above**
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
1. Create the lab repository in [gitlab](https://autolab.bits-goa.ac.in). The name of the repository must be the same as the lab name of submission. For example, if you are doing _lab1_, then create a repository named _lab1_.
1. Clone the repository into your local machine.
    ```shell
    export GIT_SSL_NO_VERIFY=1
    git clone https://autolab.bits-goa.ac.in/<your_username>/lab1.git
    ```
1. Enter into the directory.    
    ```shell
    $cd lab1
    ```
1. Login to the autolabcli using your Gitlab username and password.
    ```shell
    $autolabjs init
    ```
   You can can also give your username and password as options as follows -
    ```shell
    $autolabjs init -u <username> -p <password>
    ```
   These credentials will be securely stored in the local computer and will be valid for 120 minutes.    
1. Create another directory inside _lab1_ with the name of the language in which you want to make the submission. For example, if you want to make your submission in java, create _lab1/java_ directory.  All the java code must go into this directory. Please follow proper directory structure for code submissions.
1. Once your code is ready for submission, move into the _lab1_ directory and execute the following commands to push your code into Gitlab.   
    ```shell
    $git add .
    $git commit -m "<Any appropriate message>"
    $git push
    ```   
1. Now you can submit the code for evaluation using -     
    ```shell
    $autolabjs eval
    ```
   you will be prompted to enter the lab name, submission language and the commit hash. You can leave the commit hash field blank in order to evaluate your latest commit.\
   *OR*\
   You can also provide these fields as options as follows - 
    ```shell
    $autolabjs eval -l <lab_name> --lang <language>
    ```
    You will get the result of your submission after you have been evaluated.
1. You can go ahead and make further submissions using the steps as described above, or if you are satisfied with your submission, logout of the autolabcli using -
    ```shell
    $autolabjs exit
    ```
