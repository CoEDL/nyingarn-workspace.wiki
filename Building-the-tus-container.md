The tus container needs some configuration to be able to upload files to S3. The relevant config is in the `tus` folder and the Dockerfile is `Dockerfile.tus-build`. Unfortunately tus doesn't seem to work with minio so we need to do it this way.

Command to build the container:
```
> docker build -t arkisto/workspace-tusd -f Dockerfile.tus-build .
```

