```
export KUBECONFIG=/home/jenkins/.kube/kubeconfig_production 
docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install
kubectl get pods --all-namespaces
kubectl exec -it 
docker run --pid=host aquasec/kube-bench:latest master


cd /root/go/src/kube-bench
/root/go/bin/dep ensure -vendor-only
go build -o kube-bench .

docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install

docker run --pid=host aquasec/kube-bench:latest master


docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install
openssl rsa -in MYKEY.pem -pubout > MYKEY.pub
ssh-keygen -f MYKEY.pub -i -m PKCS8 
