PCF integrates with many Application performance monitoring solutions like New Relic or App dynamics

- cf create-user-provided-service newrelic -p license_key
- cf bind-service app-name newrelic 
- cf restage app-name (staging is required to include new relic agent in the app)

# PCF Metrics
- Go to metrics.(PCF console URL) to see the metrics view
- This works without any agents
- It shows both container and network metrics
- It shows real time data

## container metrics
- CPU, Memory, Disk

## network metrics
- Network requests, Errors, Latency

## what might spike in memory indicate?
Resource leak. Restarting and scaling may fix the issue temporarily. But should eventually fix the issue.