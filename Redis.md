```
docker run -p 6379:6379 -v $PWD/data:/data  -d redis:3.2.2 redis-server --appendonly yes --requirepass "your passwd"

https://github.com/ErikDubbelboer/phpRedisAdmin
docker pull erikdubbelboer/phpredisadmin:v1.11.0
docker run -it --rm -e REDIS_1_HOST=192.168.135.111 -e REDIS_1_AUTH=redispassword  -e REDIS_1_NAME=MyRedis -p 80:80 erikdubbelboer/phpredisadmin:v1.11.0