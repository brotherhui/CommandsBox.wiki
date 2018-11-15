```

docker run -p 9090:9090 -v /root/prometheus-data/prometheus.yml:/etc/prometheus/prometheus.yml \
       prom/prometheus