Restarting a service example:

1. service snmpd started
* this produces no stderr or stdout

To get stdout and stderr, use the [command module](https://docs.ansible.com/ansible/latest/modules/command_module.html). 
command: service snmpd status 
