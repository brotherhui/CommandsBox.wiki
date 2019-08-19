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

yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo && yum update -y

yum install docker-ce-18.06.3.ce-3.el7 docker-ce-cli-18.06.3.ce-3.el7 containerd.io
yum install docker-ce-3:18.09.1-3.el7 docker-ce-cli-3:18.09.1-3.el7 containerd.io
yum install docker-ce-17.12.1.ce-1.el7.centos docker-ce-cli-17.12.1.ce-1.el7.centos  containerd.io
https://docs.docker.com/install/linux/docker-ce/centos/#install-docker-ce

清理垃圾镜像
docker rmi -f $(docker images -q)


systemctl start docker

docker-compose up --force-recreate