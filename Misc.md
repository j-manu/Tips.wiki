**Fixing MKV with seeking problems**

```bash
# Find track id information
mkvmerge -i file.mkv

# Create new mkv with cues (like AVI index)
# 0 is the track id of the video file
mkvmerge -o new_file.mkv --cues 0:iframes file.mkv
```

