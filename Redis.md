```
docker run -p 6379:6379 -v $PWD/data:/data  -d redis:3.2.2 redis-server --appendonly yes --requirepass "your passwd"
docker pull erikdubbelboer/phpredisadmin:v1.11.0