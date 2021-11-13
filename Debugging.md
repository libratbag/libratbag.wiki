# Visual Studios Code (vscode)
Below will help you get configured with the vscode gdb. 

You will need the [c++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

Below has two methods for building / debugging:
1. Native
2. Docker file (work in progress). 

> [Dockerfile Setup](https://github.com/libratbag/libratbag/wiki/Dockerfile) . 
> You may need to perform extra steps to get docker file debugging support working in vscode. 


## GDB: Prompt for higher privileges

> Code needs to run with higher privileges. Running vscode with sudo or as root is bad for whole host of security reasons. 
> Below grants the debugger special permission via `pkexec`. 

In `.vscode` folder create a file `gbd`  (path should be `.vscode/gbd`) with the following:
```bash
pkexec /usr/bin/gdb "$@"
```
make sure to `chmod` the file with run/execute  capabilities example config  `chmod 777 gbd`. 
## Tasks config
create task file `.vscode/tasks.json` and place the following
```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "command": "meson builddir --debug --wipe && ninja -C builddir"
        }, 
        {
            "label": "build-docker",
            "type": "docker-compose",
            "dockerCompose": {
                "up": {
                    "detached": false,
                    "build": true, 
                    "services": ["ratbag"]
                },
                "files": [
                    "${workspaceFolder}/docker-compose.yml"
                ]
            }
        }        
    ]
}
```
## Launch Config
create file `.vscode/launch.json` and add the following:
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/builddir/ratbagd",
            "args": ["--verbose=raw"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "miDebuggerPath": "${workspaceFolder}/.vscode/gdb",
            "externalConsole": false,
            "MIMode": "gdb",
            
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "build"
        },         {
            "name": "(gdb) Launch-Docker",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/builddir/ratbagd",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "miDebuggerPath": "${workspaceFolder}/.vscode/gdb",
            "externalConsole": false,
            
            "MIMode": "gdb",  

            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
    
            
            "preLaunchTask": "build-docker",
            "sourceFileMap": {
                "/ratbag/src": "${workspaceFolder}/src",
                "/ratbag/ratbagd": "${workspaceFolder}/ratbagd",                
                "/ratbag": "${workspaceFolder}"

             },
        }
    ]
}

```