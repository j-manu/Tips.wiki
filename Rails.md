**Maintenance page for Rails**

```apache
RewriteEngine on

RewriteCond %{DOCUMENT_ROOT}/../tmp/stop.txt -f
RewriteCond %{SCRIPT_FILENAME} !-f
RewriteCond %{SCRIPT_FILENAME} !503.html

RewriteRule ^.*$ /503.html [L]
```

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

```
#Customize json output like this:
def to_json(options = {}) 
  Exam.include_root_in_json = false
  super(options.merge(:only => [ :id, :name, :term, :creator_id ])) 
end

render :json => @exams # This will call the customized version (if exist) only if the @exams is an Array. Not an ActiveRecord::Relation
```

```
You can check for existence of certain mime types with Mime::Type.lookup_by_extension(:json). You can also iterate over all registered mime types by cycling through the constant like so Mime::EXTENSION_LOOKUP.each { |m| puts m}
```