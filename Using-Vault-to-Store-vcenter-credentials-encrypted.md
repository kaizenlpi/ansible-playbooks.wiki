# Simplify things
* in your ansible.cfg, add "vault_password_file=/home/youruser/vaultpassword/vault.txt
* You no longer will be interactively prompted to enter your password in. 

NOTE: Restrict directory or file permissions since this is a plaintext password. 

See:
NOTE: I can't lock down permissions using chmod b/c my user needs access to run files. 

Consider securing your vault password file this way:
1. https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-access_control_lists
2. https://www.golinuxcloud.com/restrict-root-directory-extended-attributes/
