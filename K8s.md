export KUBECONFIG=/home/jenkins/.kube/kubeconfig_production 
docker run --rm -v `pwd`:/host aquasec/kube-bench:latest install
kubectl get pods --all-namespaces
kubectl exec -it 
docker run --pid=host aquasec/kube-bench:latest master

kubectl run --namespace ac2-system test --restart=Never --rm --tty -i --image java:8-jdk --command -- bash


kubectl exec -it test -n ac2-system /bin/bash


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


kubectl config view

kubectl config set-credentials consul-admin --username=consul-development-ac2-system-consul --kubeconfig=/root/kube-config-development2 


