
### Proposed Module Structure ###

[[images/module-structure.png]]

<details><summary>PlantUML code for module diagram</summary>
<pre>
@startuml
namespace lib{
    namespace cli{
        namespace input{
           
        }
        namespace output{
           
        }
    }
    namespace controller{
        
    }
    namespace model{
        
    }
    namespace utils{
       
    }
}

namespace test{
    namespace integration{
        
    }
    namespace feature{
        namespace features{
           
        }
        namespace steps{
            
        }
    }
    namespace unit{
        namespace lib{
            namespace cli{
                namespace input{
                    
                }
                namespace output{
                    
                }
            }
            namespace controller{
                
            }
            namespace model{
                
            }
            namespace utils{
               
            }
        }
    }
}

lib.controller --> lib.cli.input
lib.controller --> lib.cli.output
lib.controller --> lib.model
lib.model --> lib.utils
lib <-- test.feature.steps
lib <-- test.integration
lib <-- test.unit.lib
@enduml
</pre>
</details>