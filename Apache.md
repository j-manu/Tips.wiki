**X-Sendfile**

https://tn123.org/mod_xsendfile/

```bash
apxs2 -cia mod_xsendfile.c
```

In virtualhost definition

```apache
XSendFile on
XSendFilePath path
```

By default Xsendfile is off and the path includes document root and below. Define the path to include 
the main directory of the rails app to server files stored in non public folders

***