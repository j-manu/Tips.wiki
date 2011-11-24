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