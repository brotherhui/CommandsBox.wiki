```
## 操作k8s
export KUBECONFIG=/home/jenkins/.kube/kubeconfig_production 
kubectl run --namespace xxx-system test --restart=Never --rm --tty -i --image java:8-jdk --command -- bash
kubectl exec -it test -n xxx-system /bin/bash
kubectl get pods --all-namespaces
kubectl exec -it 
kubectl config use-context development-k8s
kubectl get clusterrolebinding jenkins-user -o yaml
kubectl apply -f init-k8s.yaml

kubectl describe secrets/nextgen-nexus-security-pull-secret --namespace xxx-system


export KUBECONFIG=/root/development.cfg
kubectl get pods -n xxx-system 
kubectl delete po prometheus-cassandra-xxx-system-test -n xxx-system

kubectl delete secret cassandra-prometheus-token-z4jqj -n xxx-system

kubectl delete deployment graphite-exporter -n xxx-system
kubectl delete configmap graphite-mapping-conf -n xxx-system
kubectl delete configmap prometheus-cassandra-xxx-system-tests -n xxx-system
kubectl delete secret prometheus-cassandra-prometheus -n xxx-system
kubectl delete svc prometheus-graphite -n xxx-system
kubectl delete svc cassandra-graphite -n xxx-system
kubectl delete svc cassandra-prometheus -n xxx-system
kubectl delete ingress prometheus-graphite -n xxx-system
kubectl delete StorageClass prometheus-storage -n xxx-system

kubectl exec -it consul-development-xxx-system-0 -n xxx-system /bin/sh

kubectl delete pod elasticsearch-xxx-system-elasticsearch-client-5dd4d75b5c-bhdt7  -n xxx-system --grace-period=0 --force
kubectl get pod -n xxx-system | grep Unknown | cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n xxx-system --grace-period=0 --force;  done

kubectl get event -n xxx-system

kubectl get pod -n xxx-system | grep Terminating| cut -f1 -d " " > pods.report
cat pods.report | while read CMD; do     kubectl delete pod $CMD  -n xxx-system --grace-period=0 --force;  done

## 操作kubeconfig
kubectl config view
https://www.ibm.com/developerworks/community/blogs/fe25b4ef-ea6a-4d86-a629-6f87ccf4649e/entry/Configuring_the_Kubernetes_CLI_by_using_service_account_tokens1?lang=en

#### 获取token
kubectl -n xxx-system describe secret $(kubectl -n xxx-system get secret | grep consul-development-xxx-system-consul-token-qzxt4 | awk '{print $1}') | grep token: | awk '{print $2}' 

## 如何做RBAC

#### 创建用户 sevice account
vi 一个yaml文件如下， 然后kubectl apply -f init-k8s.yaml

apiVersion: v1
kind: ServiceAccount
metadata:
  name: prague-pentester1
  namespace: xxx-system

---
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: external-tester
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["get", "list","watch"]

---
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: prague-pentester1-binding
subjects:
  - kind: ServiceAccount
    name: prague-pentester1
    namespace: xxx-system
roleRef:
  kind: ClusterRole
  name: external-tester
  apiGroup: rbac.authorization.k8s.io

#### 创建用户的 kubeconfig文件
kubectl get secret pentester1-token-48tkz -n xxx-system -o yaml | grep ca.crt: | awk '{print $2}' | xargs | base64 -d > /root/ca.crt
kubectl config set-cluster k8s.development.xxx.io --server=https://api.k8s.development.xxx.io --certificate-authority=/root/ca.crt --embed-certs=true --kubeconfig=/root/kube-config-pentester1

kubectl config set-context k8s.development.xxx.io --cluster=k8s.development.xxx.io --user=pentester1  --kubeconfig=/root/kube-config-pentester1
kubectl config use-context k8s.development.xxx.io --kubeconfig=/root/kube-config-pentester1

kubectl config set-credentials pentester1 --token=$(kubectl get secret pentester1-token-48tkz -n xxx-system -o jsonpath={.data.token} | base64 -d) --kubeconfig=/root/kube-config-pentester1

kubectl config use-context consul.development.xxx.io  --kubeconfig=/root/kube-config-development3
kubectl config current-context

#### 其他相关命令* 
kubectl config set-credentials consul-admin --username=consul-development-system-consul --kubeconfig=/root/kube-config-development2 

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

#启动一个pod, 可以从这个pod进去操作其他pod
kubectl run --namespace xxx-system test --restart=Never --rm --tty -i --image java:8-jdk --command -- bash


kubectl exec -it test -n xxx-system /bin/bash
apt-get update --fix-missing
apt-get install -y netcat
apt-get install -y telnet
apt-get install -y curl

# simple helloworld
apiVersion: apps/v1beta2
kind: Deployment
metadata:
 name: simple-deployment
 namespace: default
 labels:
   k8s-app: simple
spec:
 selector:
   matchLabels:
     k8s-app: simple
 replicas: 3
 template:
   metadata:
     labels:
       k8s-app: simple
   spec:
     containers:
       - name: nginx
         image: quay.io/coreos/example-app:v1.0
         ports:
           - name: http
             containerPort: 80

---
kind: Service
apiVersion: v1
metadata:
  name: simple-service
  namespace: default
  annotations:
    external-dns.alpha.kubernetes.io/hostname: xxxx.xxx.com
    service.beta.kubernetes.io/aws-load-balancer-internal: 0.0.0.0/0
spec:
  selector:
    k8s-app: simple
  ports:
  - protocol: TCP
    port: 80
  type: LoadBalancer



```

kubectl create secret tls custom-tls-cert --key /path/to/tls.key --cert /path/to/tls.crt

