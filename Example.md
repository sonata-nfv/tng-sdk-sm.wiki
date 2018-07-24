# Example

To create a new FSM, run

	tng-sm new --type fsm foo

This creates the directory `foo-fsm`. The actual FSM code needs to be added at `/foo-fsm/foo/foo.py`.
The `start_event` of an FSM is executed just after VNF instantiation. At this stage, it is often
required to SSH into the VNF and perform some config. An example of a `start_event` method could be

	
    def start_event(self, content):
	    """
	    This method handles a start event.
	    """
	    # Extract the mgmt ip of the VNF from the VNFR
	    vnfc = content['vnfr']['virtual_deployment_units'][0]['vnfc_instance'][0]
	    mgmt_ip = vnfc['connection_points'][0]['interface']['address']
	    # Initiate SSH connection with the VM
	    ssh_client = Client(mgmt_ip,username='foo',password='bar')
	    # Execute command on remote
	    ssh_client.sendCommand("mkdir foo")
	    # Dummy content
	    response = {'status': 'completed'}
	    return response
	

To test this `start_event` method, the `content` input parameter is required as if the FSM will receive it
at runtime. It can be generated based on the VNFD of the VNF with

	tng-sm generate --type vnfr --descriptor foobar.yml output.yml

`/examples/generated/output.yml` was generated based on the descriptor at `/examples/vnfd/foobar.yml`. Some fields in the generated file 
need to be extended with runtime information of the VM that will be used to test the FSM. These fields are 
marked as `< ... >`.

Next, the `start_event` method can be tested by running

	tng-sm execute --event start --payload output.yml foo-fsm

The CLI will return the output of the event.

To delete this FSM, use

	tng-sm delete foo-fsm