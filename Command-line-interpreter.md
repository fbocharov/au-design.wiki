Basic command line interpreter with support of weak and strong quoting, some commands and environment variables.

####Supported commands:
* cat
* pwd
* echo
* wc
* grep

**NOTE**: any other command will be executed in external shell 

#Source code

Can be found [here](https://github.com/fbocharov/au-design/pull/1)

#Installation

1. Clone repository
2. Run ```mvn install``` to build project
3. ???
4. PROFIT!!!

#Testing
1. Just run ```mvn test```

#Running
1. Run ```java ru.spbau.bocharov.cli.REPL``` and enjoy

#Add new command
To add new command one should inherit from ```ru.spbau.bocharov.commands.BaseCommand``` and implement ```execute``` method. Command can access arguments which were passed to it through ```arguments``` field in ```BaseCommand```.
Also one needs to add command to command registry in ```ru.spbau.bocharov.commands.CommandFactory```. Key should be command name which user will input in command line and value is command's class object.

Tests for new code are encoraged.