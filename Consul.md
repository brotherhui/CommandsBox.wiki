```
helm upgrade --install --namespace ac2-system --version 0.0.1 --set-string environment=development,domain=hps.ac2.io consul-development-ac2-system consul
helm delete consul-development-ac2-system --purge

kubectl exec -it consul-development-ac2-system-0 -n ac2-system /bin/sh

kubectl delete pod elasticsearch-ac2-system-elasticsearch-client-5dd4d75b5c-bhdt7  -n ac2-system --grace-period=0 --force
kubectl get pod -n ac2-system | grep Unknown | cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n ac2-system --grace-period=0 --force;  done

kubectl get event -n ac2-system

kubectl get pod -n ac2-system | grep Terminating| cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n ac2-system --grace-period=0 --force;  done


curl http://consul.development.hps.ac2.io/v1/catalog/nodes >payload.json

curl \
    --request PUT \
    --data @payload.json \
    http://consul.development.hps.ac2.io/v1/catalog/register

curl \
    --request PUT \
    --data @catelog_service.json \
    http://consul.development.hps.ac2.io/v1/catalog/register


curl -k https://consul.security.hps.ac2.io/v1/snapshot?dc=ap-southeast-2 -o snapshot.tgz
curl  --request PUT --data-binary @snapshot.tgz http://consul.development.hps.ac2.io/v1/snapshot

/bin/consul agent -ui -domain=consul -data-dir=/var/lib/consul -server -bootstrap-expect=3 -disable-keyring-file -bind=0.0.0.0 -advertise=100.99.235.20 -retry-join consul-development-ac2-system-1.consul-development-ac2-system.ac2-system.svc -retry-join consul-development-ac2-system-2.consul-development-ac2-system.ac2-system.svc -client=0.0.0.0 -dns-port=8600 -http-port=8500
echo 'export GOROOT=/usr/local/go/bin/go' >> ~/.bashrc
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOROOT/bin:$GOPATH/bin' >> ~/.bashrc
apt-get install -y golang



vi /etc/consul.d/agent.json

systemctl restart consul_agent
journalctl -fu consul_agent

/etc/systemd/system
vi 
systemctl daemon-reload
sudo su root
apt-get remove golang --purge
wget https://storage.googleapis.com/golang/go1.7.3.linux-amd64.tar.gz
tar -xvf go1.7.3.linux-amd64.tar.gz  -C /usr/local

wget https://storage.googleapis.com/golang/go1.10.2.linux-amd64.tar.gz
tar -xvf go1.10.2.linux-amd64.tar.gz  -C /usr/local


vi ~/.profile
add this 2 line to last

export GOPATH=/home/ubuntu/gocode
export GOROOT=/usr/local/go
export PATH=$PATH:$GOROOT/bin:$GOPATH/bin
source ~/.profile




go get -u github.com/hashicorp/go-discover/cmd/discover
go get -u github.com/hashicorp/go-discover


cd /home/ubuntu/gocode/src/github.com/hashicorp/go-discover
vi discover.go
add 2 lines from https://github.com/hashicorp/go-discover for k8s provider
go get -u github.com/hashicorp/go-multierror
go get -u github.com/mitchellh/go-homedir
go get -u k8s.io/api/core/v1
go get -u k8s.io/client-go/kubernetes




go get -u k8s.io/client-go/plugin/pkg/client/auth
go get -u k8s.io/client-go/rest
go get -u k8s.io/client-go/tools/clientcmd
go get -u k8s.io/apimachinery/pkg/apis/meta/v1

cd /home/ubuntu/gocode/src/github.com/hashicorp/go-discover/cmd/discover
go build
cp discover /home/ubuntu/gocode/bin

consul agent -bind="172.29.27.82" -advertise="172.29.27.82" -datacenter="dc1" -data-dir="/opt/consul" -node="cassandra-172.29.27.82" -server=false -retry-join "provider=k8s label_selector=\"component=consul-development-ac2-system-consul\" kubeconfig=/home/ubuntu/kube-config-development namespace=ac2-system" 

mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul
make tools
make dev
不好用。。。

#成功安装
wget https://releases.hashicorp.com/consul/1.2.3/consul_1.2.3_linux_amd64.zip
yum install unzip
unzip consul_1.2.3_linux_amd64.zip 

consul agent -bind="172.29.27.82" -advertise="172.29.27.82" -datacenter="dc1" -data-dir="/opt/consul" -node="cassandra-172.29.27.82" -server=false -retry-join "provider=k8s label_selector=\"app=consul,component=server\" host_network=true kubeconfig=/home/ubuntu/kube-config-development namespace=ac2-system" 

yum install -y net-tools

set +x; curl --request PUT --data 'cat /root/kube-config-development3' http://consul-ui.development/v1/kv/k8s/consul_kube_config

curl -ks http://consul-ui.development/v1/kv/k8s/consul_kube_config | jq -r '.[0] .Value' | base64 -d
```
