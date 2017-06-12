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

