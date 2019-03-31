```
https://github.com/kuzzleio/kuzzle
他是一个直接可用的中间件， 内置了elastic, redis。 提供了基本的CRUD, 通知订阅， 用户管理， 登陆能力。 可以基于这个服务进行快速的开发。
比如聊天室， 共享画图等。
1. requirements:
# nodejs
curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
yum install nodejs

#bzip2
yum install bzip2

2. install kuzzle
sysctl -w vm.map_map_count=262144
echo "vm.max_map_count=262144" >> /etc/sysctl.conf

curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

chmod +x /usr/local/bin/docker-compose
sudo bash -c "$(curl https://get.kuzzle.io/)"
docker-compose up

http://192.168.135.111:7512/?pretty

3. install admin console
git clone https://github.com/kuzzleio/kuzzle-admin-console
npm install
npm rebuild node-sass
npm run prepublishOnly
npm start
http://localhost:3000
