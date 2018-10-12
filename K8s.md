```
## 操作k8s
export KUBECONFIG=/home/jenkins/.kube/kubeconfig_production 
kubectl run --namespace ac2-system test --restart=Never --rm --tty -i --image java:8-jdk --command -- bash
kubectl exec -it test -n ac2-system /bin/bash
kubectl get pods --all-namespaces
kubectl exec -it 
kubectl config use-context development-k8s
kubectl get clusterrolebinding jenkins-user -o yaml
kubectl apply -f init-k8s.yaml

kubectl describe secrets/nextgen-nexus-security-pull-secret --namespace ac2-system


export KUBECONFIG=/root/development.cfg
kubectl get pods -n ac2-system 
kubectl delete po prometheus-cassandra-ac2-system-test -n ac2-system

kubectl delete secret cassandra-prometheus-token-z4jqj -n ac2-system

kubectl delete deployment graphite-exporter -n ac2-system
kubectl delete configmap graphite-mapping-conf -n ac2-system
kubectl delete configmap prometheus-cassandra-ac2-system-tests -n ac2-system
kubectl delete secret prometheus-cassandra-prometheus -n ac2-system
kubectl delete svc prometheus-graphite -n ac2-system
kubectl delete svc cassandra-graphite -n ac2-system
kubectl delete svc cassandra-prometheus -n ac2-system
kubectl delete ingress prometheus-graphite -n ac2-system
kubectl delete StorageClass prometheus-storage -n ac2-system

kubectl exec -it consul-development-ac2-system-0 -n ac2-system /bin/sh

kubectl delete pod elasticsearch-ac2-system-elasticsearch-client-5dd4d75b5c-bhdt7  -n ac2-system --grace-period=0 --force
kubectl get pod -n ac2-system | grep Unknown | cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n ac2-system --grace-period=0 --force;  done

kubectl get event -n ac2-system

kubectl get pod -n ac2-system | grep Terminating| cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n ac2-system --grace-period=0 --force;  done

## 操作kubeconfig
kubectl config view
https://www.ibm.com/developerworks/community/blogs/fe25b4ef-ea6a-4d86-a629-6f87ccf4649e/entry/Configuring_the_Kubernetes_CLI_by_using_service_account_tokens1?lang=en

#### 获取token
kubectl -n ac2-system describe secret $(kubectl -n ac2-system get secret | grep consul-development-ac2-system-consul-token-qzxt4 | awk '{print $1}') | grep token: | awk '{print $2}' 

#### 创建kubeconfig文件
kubectl get secret consul-development-ac2-system-consul-token-qzxt4 -n ac2-system -o yaml | grep ca.crt: | awk '{print $2}' | xargs | base64 -d > /root/ca.crt
kubectl config set-cluster consul.development.hps.ac2.io --server=https://api.k8s.development.hps.ac2.io --certificate-authority=/root/ca.crt --embed-certs=true --kubeconfig=/root/kube-config-development3

kubectl config set-context consul.development.hps.ac2.io --cluster=consul.development.hps.ac2.io --user=consul-development-ac2-system-consul  --kubeconfig=/root/kube-config-development3

kubectl config set-credentials consul-development-ac2-system-consul --token=$(kubectl get secret consul-development-ac2-system-consul-token-qzxt4 -n ac2-system -o jsonpath={.data.token} | base64 -d) --username=consul-development-ac2-system-consul --kubeconfig=/root/kube-config-development3

##### 用不到这个
kubectl config use-context consul.development.hps.ac2.io  --kubeconfig=/root/kube-config-development3
kubectl config current-context

#### 其他相关命令* 
kubectl config set-credentials consul-admin --username=consul-development-ac2-system-consul --kubeconfig=/root/kube-config-development2 

cat ${ADMIN_CONFIG} | grep certificate-authority-data | cut -d: -f2 | xargs | base64 -d > /root/.kube/${VPC_NAME}/ca.crt
cat ${ADMIN_CONFIG} | grep client-certificate-data | cut -d: -f2 | xargs | base64 -d > /root/.kube/${VPC_NAME}/kubelet.crt
cat ${ADMIN_CONFIG}| grep client-key-data | cut -d: -f2 | xargs | base64 -d > /root/.kube/${VPC_NAME}/kubelet.key

#### Create the Cluster
kubectl config set-cluster ${VPC_NAME}-k8s \
--server=https://api.k8s.${VPC_NAME}.${CLUSTER}.${DOMAIN} \
--certificate-authority=/root/.kube/${VPC_NAME}/ca.crt

#### Create the credentials
kubectl config set-credentials admin-${VPC_NAME} \
--client-certificate=/root/.kube/${VPC_NAME}/kubelet.crt \
--client-key=/root/.kube/${VPC_NAME}/kubelet.key

#### Create the context
kubectl config set-context ${VPC_NAME}-k8s --cluster=${VPC_NAME}-k8s --user=admin-${VPC_NAME}




docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install

docker run --pid=host aquasec/kube-bench:latest master


kops create secret --name myfirstcluster.k8s.local sshpublickey admin -i /tmp/keys/ide-production-pubilickey
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCba7ymnrs0Zgak+z6zsQA3nUsz8KEdwU1HJ2J6k52rYk/b2wTu97DNdjDqmrSQaEF3ybiuKM6ISyJTj05pfVwF/sQaQFMLBbV2LesTnstJ7r5+1bbkLBNM4QiB30TGY6J0Bqhu+y1jYn0MC+lWwkfbdBJYgnU6Eo7l3pEFfJjGmVVUsHoXd5iyJSAXf1kbb49J4XJwlkvPILwf+s71DU+jkfvlW6+MOyfOPqWrNLjoHO477fFa6NCBUvDOVFrehwbfVANCnesSR/Hb40iEJvRO/NR+txMDbgZprb4+i3Ji0KmG9daZITRUm5VC6ffJeAz0RV2ZQF199LMBiasdzM6v

kops create cluster \
  --state ${KOPS_STATE_STORE} \
  --ssh-public-key="/tmp/keys/id_rsa.pub2" \
  --zones=ap-southeast-2a \
  ${NAME}

docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install
openssl rsa -in MYKEY.pem -pubout > MYKEY.pub
ssh-keygen -f MYKEY.pub -i -m PKCS8 

sudo su root


helm list

helm delete  prometheus-cassandra-ac2-system --purge

helm upgrade --install --namespace ac2-system --version 0.0.2 --set-string environment=development,domain=hps.ac2.io prometheus-cassandra-ac2-system prometheus-cassandra
helm test prometheus-cassandra-ac2-system


kubectl get deployment -n ac2-system

kubectl describe po prometheus-cassandra-ac2-system-test --namespace ac2-system


echo "test_lxh_tcp 1234 $(date +%s)" | nc cassandra-graphite.development.hps.ac2.io 80
echo "test_lxh_udp 1234 $(date +%s)" | nc -u -w1 cassandra-graphite.development.hps.ac2.io 80

echo 'test_tcp hello-message $(date +%s)' | nc cassandra-graphite.development.hps.ac2.io 80
echo 'test_tcp hello-message $(date +%s)' | nc localhost 9109

echo "test_tcp 2234 $(date +%s)" | nc cassandra-graphite.development.hps.ac2.io 9109
echo "test_tcp 1234 $(date +%s)" | nc localhost 9109


echo "test_tcp 2234 $(date +%s)" | nc cassandra-graphite.ac2-system 9109
kubectl exec -it grafana-monitor-583003f-ac2-system-59c79d77c-dmqf6  -n ac2-system /bin/bash
kubectl exec -it grafana-monitor-e3221c0-ac2-system-57b6648d6-rv4c6 -n ac2-system /bin/bash

```

