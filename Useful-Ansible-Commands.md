**Limit a specific ansible command to specific host**

Argument: --limit

This argument can be used to limit a command to specific host within the group of servers. --limit can either perform exact match or regex.

`$ ansible all -a "service networking restart" --limit "192.168.1.195"`

Or, using regex:

`$ ansible all -a "service networking restart" --limit ~"*\.195"`

~ is used to specify that it needs to do a regex match.

Or, wildcard works:

`$ ansible all -a "service networking restart" --limit "*.195"`

**Manage Groups and Users**

Module: group

`$ ansible all -m group -a "name=test state=present"'

Module: user

' ansible all -m user -a "name=john group=test createhome=yes"`

To create an ssh key for new user, you can use another parameter _generate_ssh_key=yes_.

**Managing Directories and files**

Module: file

Create a directory:

`$ ansible webservers -m file -a "dest=/etc/tmp/test mode 777 state=directory"'

