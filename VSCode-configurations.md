The following configurations were used for development on Microsoft's VSCode. 

```json
{
    "version": "0.2.0",
    "configurations": [
        
        {
            "type": "node",
            "request": "launch",
            "useWSL": true,
            "name": "Launch Program",
            "program": "${workspaceFolder}\\index.js",
        },
        {
            "type": "node",
            "request": "launch",
            "useWSL": true,
            "name": "Mocha All",
            "program": "${workspaceFolder}\\node_modules\\mocha\\bin\\_mocha",
            "args": [
                "--timeout",
                "999999",
                "--colors",
                "${workspaceFolder}\\test"
            ],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen"
        },
        {
            "type": "node",
            "request": "launch",
            "useWSL": true,
            "name": "Mocha Current File",
            "program": "${workspaceFolder}\\node_modules\\mocha\\bin\\_mocha",
            "args": [
                "--timeout",
                "999999",
                "--colors",
                "${file}"
            ],
            "console": "integratedTerminal",
            "internalConsoleOptions": "neverOpen"
        }
    ]
}
```