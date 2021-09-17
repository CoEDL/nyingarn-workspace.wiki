# To build the production containers:
```
> ./build-production-containers {version major}.{version minor}.{version patch}
```

And follow the prompts.

If you choose to push the containers to github they will go to the arkisto organisation. The containers will be tagged workspace-api and workspace-ui respectively.

# To build the tus container

You probably don't need to do this at all. At the very least, not very often.

```
docker build -t arkisto/workspace-tusd -f Dockerfile.tus-build .
docker login
docker push arkisto/workspace-tusd:latest
```

