**bandwidth throttling**

```bash
#creates a pipe that only allows up to 15KB/s to go through. 
sudo ipfw pipe 1 config bw 15KByte/s

# will attach that pipe to the outgoing traffic on port 80, effectively limiting the outgoing traffic of the web server.
sudo ipfw add 1 pipe 1 src-port 80

# delete the pipe
sudo ipfw delete 1 
```
A bash script with configurable speed, port, delay for throttling -https://gist.github.com/1391179
All these work only in bsd/osx 

***

**Flush DNS Cache**

```bash
sudo killall -HUP mDNSResponder
```

***

**House Keeping**

```
# disable the creation of .DS_Store files on network volumes
defaults write com.apple.desktopservices DSDontWriteNetworkStores true
```