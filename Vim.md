**Search & replace across multiple file**

```
:args helpers/* admin/*
# update only saves the affected files
:argdo %s/is_released/released/gec | update
```


