#### remove a service
```bash
# if managed by /etc/init.d/ scripts
update-rc.d -f jenkins remove

# more info on upstart here
http://askubuntu.com/questions/19320/whats-the-recommend-way-to-enable-disable-services
```