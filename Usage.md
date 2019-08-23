The `tng-sm` CLI tool can be used as follows

```
usage: tng-sm [-h] [-v] {new,generate,execute} ...

5GTANGO tng-sm tool

optional arguments:
  -h, --help            show this help message and exit
  -v, --verbose         Verbose output

subcommands:

  {new,generate,execute}
    new                 creating new specific managers
    generate            generate payloads for testing
    execute             execute testing events
```

# Subcommand new

The `new` subcommand is used to create an empty SSM or FSM, based on a template. The subcommand can be used as

```
usage: tng-sm new [-h] -t TYPE -n NAME

optional arguments:
  -h, --help            show this help message and exit
  -t TYPE, --type TYPE  Provide the type of specific manager, should be
                        either.'ssm' or 'fsm'.
  -n NAME, --name NAME  provide the name of specific manager
```

This command will create a new directory with the name `<name>-<type>`, which contains all files required to build a specific manager and to connect it to the 5GTANGO MANO Framework. The structure of the directory is as follows

```
<name>-<type>
│   README.md
│   setup.py
│   Dockerfile
└───base
│   │   README.md
│   │   setup.py
│   └───smbase
│       │   smbase.py
│       │   messaging.py
│       │   __init__.py
└───<name>
    │   <name>.py
    │   ssh.py
    │   __init__.py
    │   __main__.py
```

# Subcommand generate

# subcommand execute