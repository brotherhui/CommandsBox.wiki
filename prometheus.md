```
docker run -p 9090:9090 -v /root/prometheus-data \
       prom/prometheus --config.file=/root/prometheus-data/prometheus.yml