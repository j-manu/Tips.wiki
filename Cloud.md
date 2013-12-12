```bash
# Copy from s3 to google cloud storage
gsutil -m cp -a public-read -rn -L /tmp/upload_manifest.txt s3://s3_bucket_name/* gs://google_bucket_name
```