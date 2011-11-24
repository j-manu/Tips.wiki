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
Use ssh-copy-id to install your public key in a remote machine's authorized_keys. Also takes care of the permissions of the remote user's .ssh and .ssh/authorized_keys.
```
```
ssh -t reachable_host ssh unreachable_host. Enables to connect to a host unreachable from current network but reachable from reachable_host's network.
```
```
To navigate to a directory, run a command and get back: (cd /to/dir && cmd_to_run)
```
```
Rsync: rsync --recursive -avz -e "ssh -p 2020" user@machine:/path dest
```
```
awk '!x[$0]++' filename => removes duplicates from the file without sorting.
```
```
update-rc.d -f service_name remove - removes a service from startup.
```
```
cat a b b | sort | uniq -u > c   # c is set difference a - b
```
```
# select 1000 random lines from a file
awk 'BEGIN { srand() } { l[NR]=$0 } END { for(i=1;i<=1000;i++){print l[int(rand() * NR + 1)]; } }' 2011.csv
```