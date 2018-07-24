# Usage

	
	usage: tng-sm [--version] [--help]

	These are the subcommands for tng-sm:

	    new            Create a new specific manager
	    delete         Delete an existing specific manager
	    execute        Execute an event of a specific manager
	    generate       Generate artefacts to be used when executing specific managers

	usage: tng-sm new <specific manager name>

	    --path         Path where new specific manager should be stored
	    --type         Type of specific manager to be created: "ssm" or "fsm"

	usage: tng-sm delete <specific manager name>

	    --path         Path where specific manager can be found

	usage: tng-sm execute <specific manager name>

	    --path         Path where specific manager can be found
	    --event        Event that needs to be executed: "start", "stop" or "configure"
	    --payload      Payload for the execution

	usage: tng-sm generate <name output file>

	    --type         Type of payload to be generated: "vnfr" or "nsr"
	    --descriptor   File that serves as input for generation, should be a vnfd or nsd