```
export AWS_ACCESS_KEY_ID=AKIAINNV2X7QKHGXTPUA
export AWS_SECRET_ACCESS_KEY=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

kops create secret --name myfirstcluster.k8s.local sshpublickey admin -i /tmp/keys/ide-production-pubilickey
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCba7ymnrs0Zgak+z6zsQA3nUsz8KEdwU1HJ2J6k52rYk/b2wTu97DNdjDqmrSQaEF3ybiuKM6ISyJTj05pfVwF/sQaQFMLBbV2LesTnstJ7r5+1bbkLBNM4QiB30TGY6J0Bqhu+y1jYn0MC+lWwkfbdBJYgnU6Eo7l3pEFfJjGmVVUsHoXd5iyJSAXf1kbb49J4XJwlkvPILwf+s71DU+jkfvlW6+MOyfOPqWrNLjoHO477fFa6NCBUvDOVFrehwbfVANCnesSR/Hb40iEJvRO/NR+txMDbgZprb4+i3Ji0KmG9daZITRUm5VC6ffJeAz0RV2ZQF199LMBiasdzM6v

kops create cluster \
  --state ${KOPS_STATE_STORE} \
  --ssh-public-key="/tmp/keys/id_rsa.pub2" \
  --zones=ap-southeast-2a \
  ${NAME}
docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install

# VPC version 
openssl rsa -in hps_development_key.pem -pubout > tmp.public.pub
ssh-keygen -f tmp.public.pub -i -m PKCS8 > public.pub
export SUBNET_ID=subnet-932a63da # replace with your subnet id
export SUBNET_CIDR=172.30.27.0/24 # replace with your subnet CIDR
export SUBNET_IDS=$SUBNET_IDS # replace with your comma separated subnet ids
kops create cluster --dns private --zones=ap-southeast-2a --vpc=${VPC_ID} --subnets={SUBNET_IDS} --state ${KOPS_STATE_STORE} --ssh-public-key="/root/public.pub" --dns-zone=production.xxxx.io --associate-public-ip=false ${NAME}




