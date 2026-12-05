# Prometheus
	Config
```
Url: "https://prometheus.inavitas.io/api/v1/write"
write_relabel_configs:
	- action: 'replace'
	  target_label: 'source'
	  replacement: 'enerjisa-baskent-prod-scada-monitoring'
	- action: 'replace'
	  target_label: 'cluster'
	  replacement: 'enerjisa-baskent-prod-scada'
	  
```