# Checking server log files

Checking various log files and monitoring them continuously plays major role in debugging your server issues.

However, Ansible fails to work with commands or operations that involves continuous monitoring of a file (eg: tail -f). Ansible is designed to display the output after command operation is complete and there is no way to ask Ansible to end these command logs.

Ansible can use its command module to display few lines of log files.

`$ ansible webservers -s -a "tail /var/log/auth.log" -i hosts`

If you want to filter the output of this command using grep or less, you need to perform this operation using Ansible's shell module.

`$ ansible webservers -s -m shell -a "tail /var/log/auth.log | grep 'session opened'" -i hosts`

Without using the shell module, Ansible fails to interpret the command and throws below kind of error:

"_tail: cannot open 'grep' for reading: No such file or directory_

_tail: cannot open 'session opened' for reading: No such file or directory_"