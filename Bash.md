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

From [http://stackoverflow.com/questions/392022/best-way-to-kill-all-child-processes](http://stackoverflow.com/questions/392022/best-way-to-kill-all-child-processes)
```
# Kill a process and its children
# The parent PID is 27444
# Get all the children PIDs using
pstree -p 27444
# Find the process group using 
ps ax -o  "%p %r %y %x %c " | grep 27444
# The number after PID is the process group number. Verify using a child PID.
# Assume the process group number is 27343
# kill the parent and children using
kill -TERM -27343
```

```
# rename all files to lowercase
ls | while read file;do mv $file `echo $file | sed 's/.*/\L&/'`; done
```
