# Lab 5 Cost Estimate 
- Local Kubernetes cluster via Docker Desktop: free local compute/storage. 
- Equivalent AKS deployment estimate: single small node pool such as Standard_B2s / Standard_D2s_v3 plus basic Azure Monitor if enabled. 
- Main cost drivers: node count/instance size, HPA max replicas, load balancer/gateway IP, and metric/log retention period. 
