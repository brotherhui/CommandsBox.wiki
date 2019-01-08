```

docker ps
docker run -p 3000:3000 docker.io/grafana/grafana

docker build -t brotherhui/frontpaas:v1 .

docker run -p 6379:6379 -v $PWD/data:/data  -d redis:3.2.2 redis-server --appendonly yes --requirepass "your passwd"
