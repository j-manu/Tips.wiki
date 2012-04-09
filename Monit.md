**Recreate monit environment**

```bash
# monit runs as superuser
$ su user

# if testing rvm make sure rvm is not loaded 
# before doing this

# the -i option ignores the inherited environment
# this PATH is what monit supplies by default
$ env -i PATH=/bin:/usr/bin:/sbin:/usr/sbin /bin/sh
```

***

**Monit state**

```bash
# Monit saves state and if a program fails too much
# monit disables checking (depending on the config I think)
# the problem is that the statefile persists across reboots
# So Edit /etc/init.d/monit and remove
-s /var/lib/monit/monit.state from ARGS

# and in your monit config
# put 
set statefile  /tmp/monit.state
```