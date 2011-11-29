**To disable host key checking**
```
Host 192.168.0.*
   StrictHostKeyChecking no
   UserKnownHostsFile=/dev/null
```
***

**To connect to a host unreachable from current network but reachable from reachable_host's network**
```
ssh -t reachable_host ssh unreachable_host
```

Use `ssh-copy-id` to install your public key in a remote machine's authorized_keys. Also takes care of the permissions of the remote user's .ssh and .ssh/authorized_keys.

***