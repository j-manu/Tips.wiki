**Search & replace across multiple file**
```
:args helpers/* admin/*
:argdo %s/is_released/released/gec | update
```

```bash
Search for numbers and replace them with results of expressions involving them. submatch(1) is \1 (groups in regexes)

.s@\(\d\+\)@\=(submatch(1) + 17)@
```
