<p align="center"><img src="https://github.com/sonata-nfv/tng-api-gtw/wiki/images/sonata-5gtango-logo-500px.png" /></p>

Welcome to the `tng-sdk-sm` documentation wiki. This component is used to create and test Service Specific Managers (SSM) and Function Specific Managers (FSM) for 5GTANGO network services. These managers are processes, packaged as Docker containers, that customize either the NFVO or the VNFM of the MANO Framework embedded in the 5GTANGO Service Platform. This customization capability increases the control that NS and VNF developers have over the operational runtime of their product.

To aid the developer in building these specific managers, we created a CLI tool `tng-sm`. Developers can use this tool to:

* Create an SSM or FSM template. The template is python based and provides the framework any SSM or FSM require to interact with the MANO Framework. At this point, it is up to the developer to fill out the empty routines which will customize the MANO Framework behaviour.
* Generate payloads to test FSMs. The tool can be used to mock payloads as the FSM will be receiving them from the MANO Framework at runtime.
* Test SSMs and FSMs. The tool enables the developer to execute their SSM or FSM locally and standalone, without a 5GTANGO SP or MANO Framework involved. This ensures a short cycle to develop SSMs and FSMs into a stable component, without requiring interaction with an operational SP. To emulate actual MANO Framework interaction, the tool allows mocked MANO Framework inputs (either generated with the tool or custom made) for execution commands.

# Content
* [Dependencies](Dependencies)
* [Installation](Installation)
* [Usage](Usage)
* [Example](Example)  
