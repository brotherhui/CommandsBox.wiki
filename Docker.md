```

docker ps
docker run -p 3000:3000 docker.io/grafana/grafana

docker build -t brotherhui/frontpaas:v1 .

# 情况所有镜像
docker image prune -a -f

# 国内仓库
https://www.daocloud.io/mirror

curl -sSL https://get.daocloud.io/daotools/set_mirror.sh | sh -s http://f1361db2.m.daocloud.io
service docker restart

清理垃圾镜像
docker rmi -f $(docker images -q)


systemctl start docker