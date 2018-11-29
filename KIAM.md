```
https://github.com/uswitch/kiam#deploying-to-kubernetes

1. create certs
https://github.com/uswitch/kiam/blob/master/docs/TLS.md

2. https://github.com/uswitch/kiam/tree/master/deploy download it
3. modify both agent.yaml and server.yaml
        - name: ssl-certs
          hostPath:
            # for AWS linux or RHEL distros
            # path: /etc/pki/ca-trust/extracted/pem/
            path: /usr/share/ca-certificates

To 
        - name: ssl-certs
          hostPath:
            # for AWS linux or RHEL distros
            # path: /etc/pki/ca-trust/extracted/pem/
            path: /etc/ssl/certs

4. change server.yaml
https://github.com/uswitch/kiam/issues/25#issuecomment-412550429
add this under 
spec:
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
        operator: Exists

5. apply the files
kubectl apply -f server.yaml
kubectl apply -f server-rbac.yaml
kubectl apply -f agent.yaml

6. add annotation to the used namespace
kind: Namespace
metadata:
 name: iam-example
 annotations:
   iam.amazonaws.com/permitted: ".*"