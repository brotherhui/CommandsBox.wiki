```
service cassandra restart

tail /var/log/cassandra/system.log


kubectl get deployment -n xxx-system

kubectl describe po prometheus-cassandra-xxx-system-test --namespace xxx-system

# Cassandra graphite
echo "test_lxh_tcp 1234 $(date +%s)" | nc cassandra-graphite.development.xxx.io 80
echo "test_lxh_udp 1234 $(date +%s)" | nc -u -w1 cassandra-graphite.development.xxx.io 80

echo 'test_tcp hello-message $(date +%s)' | nc cassandra-graphite.development.xxx.io 80
echo 'test_tcp hello-message $(date +%s)' | nc localhost 9109

echo "test_tcp 2234 $(date +%s)" | nc cassandra-graphite.development.xxx.io 9109
echo "test_tcp 1234 $(date +%s)" | nc localhost 9109


echo "test_tcp 2234 $(date +%s)" | nc cassandra-graphite.ac2-system 9109
kubectl exec -it grafana-monitor-583003f-xxx-system-59c79d77c-dmqf6  -n xxx-system /bin/bash
kubectl exec -it grafana-monitor-e3221c0-xxx-system-57b6648d6-rv4c6 -n xxx-system /bin/bash
```