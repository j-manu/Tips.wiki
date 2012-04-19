```bash
!!  # run last command
!$  # pick last argument
!*  # pick all arguments

```

```bash
# extract only the filename without extension

for i in *.xhtml
do 
 filename=$(basename $i}); 
 extension=${filename##*.};
 filename=${filename%.*}; 
 wkhtmltopdf -O landscape -s A3 $i $filename'.pdf'; 
done
```

```bash
#Delete large number of files:

ls|xargs -L 1000 rm
```

```bash
# remove all files older than 7 days
find /path/to/directory* -mtime +7 -exec rm {} \;

# remove all *.py files younger than 30 minutes
find /path/to/directory* -name '*.py' -mmin -30 -exec rm {} \;
```

```
# To navigate to a directory, run a command and get back
(cd /to/dir && cmd_to_run)
```

```
# Rsync 
rsync --recursive -avz -e "ssh -p port" user@machine:/path dest
```

```
# Removes duplicates from the file without sorting.
awk '!x[$0]++' filename
```

```
# Removes a service from startup.
update-rc.d -f service_name remove
```

```
# set difference c = a-b
cat a b b | sort | uniq -u > c
```

```
# select 1000 random lines from a file
awk 'BEGIN { srand() } { l[NR]=$0 } END { for(i=1;i<=1000;i++){print l[int(rand() * NR + 1)]; } }' 2011.csv
```

```
# erase a file even when it is being written into
cat /dev/null > /var/app/logfile
```