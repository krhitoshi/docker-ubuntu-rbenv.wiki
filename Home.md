## build image

```
docker build . -t krhitoshi/ubuntu-rbenv:22.04-3.2.2
docker push krhitoshi/ubuntu-rbenv:22.04-3.2.2
```

## multi-platform build

```
docker buildx create --use
docker buildx build . --platform linux/amd64,linux/arm64/v8 -t krhitoshi/ubuntu-rbenv:22.04-3.2.2
docker buildx build . --no-cache --push --platform linux/amd64,linux/arm64/v8 -t krhitoshi/ubuntu-rbenv:22.04-3.2.2
```