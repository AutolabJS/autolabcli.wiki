NOTE: These diagrams have been created by Vaibhav Garg

### Initialization ###
Used for initializing the autolabcli application.

<details><summary>PlantUML code for initialization</summary>
<pre>
@startuml
Actor user
== Init ==
autonumber
user -> index : autolab init
index -> init : init()
init -> console : log()
init -> chalk : yellow()
init -> figlet : textSync()
init -> console : log()
init -> Date : now()
init -> Math: floor()
init -> Date : now()
init -> Math: floor()
init -> Date : now()
init -> Math: floor()
init -> Math: floor()
init -> chalk : blue()
init -> console : log()
init -> inquirer : prompt(questions)
init -> "status:Spinner" : setSpinnerString()
init -> "status:Spinner" : start()
init -> chalk : red()
init -> console : log()
init -> process : exit()
init -> Date : now()
init -> Math: floor()
init -> chalk : green()
init -> console : log()
init-> fs : readdirSync()
init -> _ : without()
init -> git : init()
init -> chalk : blue()
init -> console : log()
init -> chalk : blue()
init -> console : log()
init -> request : post()
@enduml
</pre>
</details>

### Create Repository ###
Used for creating a repository on gitlab and creating a local git directory for the lab.

<details><summary>PlantUML code for Creating a repository</summary>
<pre>
@startuml
Actor user
== Create Repository ==
autonumber
user -> index : autolab git create
index -> git : createRepo()
git -> inquirer : prompt(question)
git -> console : log()
git -> chalk : green()
git -> console : log()
git -> fs : writeFile()
git -> console : log()
git -> chalk : red()
git -> console : log()
git -> chalk : yellow()
git -> console : log()
git -> console : log()
git -> request : post()
@enduml
</pre>
</details>


### Delete Repository ###
Used for deleting an repository on gitlab and deleting the local git directory for the lab.

<details><summary>PlantUML code for Deleting a repository</summary>
<pre>
@startuml
Actor user
== Delete Repository ==
autonumber
user -> index : autolab git delete
index -> git : deleteRepo()
git -> inquirer : prompt(question)
git -> chalk : green()
git -> console : log()
git -> chalk : red()
git -> console : log()
git -> chalk : yellow()
git -> console : log()
git -> request : delete()@enduml
</pre>
</details>

