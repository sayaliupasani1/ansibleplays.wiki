# Ansible's parallelism

Ansible will run the commands in parallel using multiple process forks, which makes it faster execution of commands or rather parallel.

This behavior of Ansible is default and users can choose to change this by using -f argument.

For eg:

Try below command to get the hostname for all the servers in /etc/ansible/hosts file.

`$ ansible all -a "hostname" -i hosts`

If you run this command multiple times, you will see that the sequence of servers on which the command gets executed may change. This is because Ansible uses multiple process forks and executes the commands on all servers in parallel.

You can use -f argument to tell Ansible to use only 1 fork, which means to perform the command on each server in sequence.

` ansible all -a "hostname" -f 1 -i hosts`

You might use this argument to speed up the process of running commands on multiple servers depending on how much your system and network connection can sustain.

Command breakdown:

all: all the servers in specified host file (If not specified, it looks under /etc/ansible/hosts by default.
-a: arguments
-f: fork process (default is 5)
-i: path to hosts file (default: /etc/ansible/hosts)