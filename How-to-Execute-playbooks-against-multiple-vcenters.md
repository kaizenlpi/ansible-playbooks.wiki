From the playbook. 
 
 vars_files: "{{ var_file }}"
   # input the absolute path from /home/username/vars/vault_creds1
   # input the absolute path from /home/username/vars/vault_creds2
   # on cmd line ansible-playbook playbookA.yml --extra-vars="target_name=hostname storage_size=x dc=yourdc var_file=vars/vault_creds1"