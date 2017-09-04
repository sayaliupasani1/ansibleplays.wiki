# Connection to hosts

Ansible requires to have a SSH connection to all its hosts to access them remotely. By default, it uses openssh assuming most of the systems do meet that requirement.

So, the first step to begin working on ansible is to setup a password free ssh connection between the control system and the hosts.

You can simply do it by copying the control system's public key to your hosts /.ssh/authorized_keys file.

Below command works to transfer the public key to your host/s via scp:

`scp ~/.ssh/id_rsa.pub username@host_ip/domain_name:.ssh/authorized_keys`

This will ensure that the control system can login to remote machines over ssh without providing passwords/passphrase.

Note that you might have to deal with setting proper permissions/privileges to '.ssh' and 'authorized_keys'on your remote system in case it prompts you to input passphrase while trying to ssh.
