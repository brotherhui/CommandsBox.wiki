```
docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install

docker run --pid=host aquasec/kube-bench:latest master


docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install
openssl rsa -in MYKEY.pem -pubout > MYKEY.pub
ssh-keygen -f MYKEY.pub -i -m PKCS8 
