```
1.Install helm
$ curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get > get_helm.sh
$ chmod 700 get_helm.sh
$ ./get_helm.sh

2.Install tiller, make sure kubectl has already set the config which connects to the kubenetes cluster
helm init

3.Check if pods started.
kubectl get pods --namespace kube-system

4.Check pods starts status
kubectl describe pod tiller-deploy-2146525830-qq3ha -n kube-system

5.Check helm status
helm version
[root@master-192 ~]# helm version
Client: &version.Version{SemVer:"v2.8.2", GitCommit:"a80231648a1473929271764b920a8e346f6de844", GitTreeState:"clean"}
E0312 19:16:58.415688   11926 portforward.go:331] an error occurred forwarding 50138 -> 44134: error forwarding port 44134 to pod tiller-deploy-2146525830-qq3ha_kube-system, uid : unable to do port forwarding: socat not found.
Error: cannot connect to Tiller

6. Solution
sudo yum install socat

7. After that :
[root@master-192 bin]# helm version
Client: &version.Version{SemVer:"v2.8.2", GitCommit:"a80231648a1473929271764b920a8e346f6de844", GitTreeState:"clean"}
Server: &version.Version{SemVer:"v2.8.2", GitCommit:"a80231648a1473929271764b920a8e346f6de844", GitTreeState:"clean"}


helm list

helm delete  prometheus-cassandra-ac2-system --purge

helm upgrade --install --namespace ac2-system --version 0.0.2 --set-string environment=development,domain=hps.ac2.io prometheus-cassandra-ac2-system prometheus-cassandra
helm test prometheus-cassandra-ac2-system

```

