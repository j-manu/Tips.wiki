#### Remove a service
```bash
# if managed by /etc/init.d/ scripts
update-rc.d -f jenkins remove
```
[Upstart info](http://askubuntu.com/questions/19320/whats-the-recommend-way-to-enable-disable-services)

***

#### Give preference to IPv4 over IPv6
```
# Uncomment this line in /etc/gai.conf
precedence ::ffff:0:0/96 100
```
