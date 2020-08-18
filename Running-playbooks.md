

# Run playbook against one host
1. change playbook hosts to "all"
2. add comma after ip
2.  ansible-playbook getcpu_and_mem_lin.yml -i 168.11.111.111, -v 


# Run playbook with extra variables
1. In playbook hosts is changed to '{{ target }}'
2. On command line, pass the variables found below to be substituted in the playbook during execution.

ansible-playbook add_vmcpu_lin.yml --extra-vars "target=168.11.111.111 vcenter_hostname=222.11.11.111 vcenter_username=myusername vcenter_password=mypassword vm_folder=vm_hostname vcenter_cluster=mycluster vcenter_datacenter=mydatacenter vm_name=vm machine name memory=4 cpu=3"

# Example modifying cpus
ansible-playbook modifycpu_lin.yml --extra-vars "target_name=hostname cpus=4 vcenter_hostname=222.11.11.111 vcenter_username=myusername vcenter_password=mypassword"


