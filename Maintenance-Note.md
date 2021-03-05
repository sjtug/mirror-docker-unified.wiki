# How to restart service

```
make up
docker-compose restart lug
docker-compose restart rsyncd
docker-compose restart -t 0 caddy
```

We force kill caddy because it takes about 30s to gracefully restart, which affects service quality.

# How to remove a deprecated repo

```
find <repo> -exec sleep 0.1 \; -delete
```