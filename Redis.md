```
docker run -p 6379:6379 -v $PWD/data:/data  -d redis:3.2.2 redis-server --appendonly yes --requirepass "your passwd"

https://github.com/ErikDubbelboer/phpRedisAdmin
docker pull erikdubbelboer/phpredisadmin:v1.11.0
docker run -it --rm -e REDIS_1_HOST=127.0.0.1 -e REDIS_1_AUTH=redispassword -p 8089:80 erikdubbelboer/phpredisadmin:v1.11.0