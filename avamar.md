dev issue: file doesn't have closing bracket to log file yet meaning it's not done writing to log file yet. Python script is running  

  

running playbook first 

Standarrd out is piped out...dev wasn't expecting to get a return message BEFORE the log was written completey. Seems like there is a lag like a buffer maybe on the ansible controller with the Input/Output resource just not written, so it returns back early.  

 

running python script 

log file has to be written to disk as input for python script 

  

Solution: I found a solution to this here. Using the OP's example you basically run 

  

stdbuf -oL /homedir/MyScript &> some_log.log 

  

and then the buffer gets flushed after each line of output. I often combine this with nohup to run long jobs on a remote machine. 

  

stdbuf -oL nohup 

  

Don't need to use nohup b/c were not disconnecting 

 

 

Command to use:  

 

stdbuf -oL ansible-playbook getcpu_lin.yml --extra-vars \"target=168.44.244.179 service_name=\" >log/getcpu_lin.yml.200812_112555.log  