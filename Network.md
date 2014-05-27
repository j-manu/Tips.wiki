**Check if a port is accepting connection**

```
nc -vz IP PORT
```

**UFW**

```bash
# show current status
ufw status numbered

# The rules are pplied from top to bottom. So if we want to deny
# traffic then it has to come first. This will insert the DENY
# rule as the 1st rule
ufw insert 1 deny from IP
```
