**Maintenace page for Rails**

```apache
RewriteEngine on

RewriteCond %{DOCUMENT_ROOT}/../tmp/stop.txt -f
RewriteCond %{SCRIPT_FILENAME} !-f
RewriteCond %{SCRIPT_FILENAME} !503.html

RewriteRule ^.*$ /503.html [L]
```

***

**Logrotate for rails**
```bash
vi /etc/logrotate.d/app

/var/www/app/shared/log/*.log {
  daily
  missingok
  rotate 5
  compress
  delaycompress
  notifempty
  copytruncate
}
```