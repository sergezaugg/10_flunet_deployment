# Local Kubernetes deployment with data service

### Examine k8s environment

```powershell
# check availabel nodes 
kubectl get nodes
# lists the storage types available in cluster
kubectl get storageclass
```

### Start (stop) app-stack

```powershell
# creates or update app-stack
kubectl apply -f k8s-service-nodeport/k-flunet-service-nodeport.yaml
 
# scale up or down (will make running browser sessions inconsistent)
kubectl scale deployment -l depl-mode=flunet-service --replicas=0
kubectl scale deployment -l depl-mode=flunet-service --replicas=2

# roll out new version (will make running browser sessions inconsistent)
kubectl rollout restart deployment flunet-minidash
kubectl rollout restart deployment flunet-explorer

# Stop all FluNet application Pods
kubectl delete -f k8s-service-nodeport/k-flunet-service-nodeport.yaml


```

http://localhost:30218

http://localhost:30217

### Check running app-stack

```powershell
# Display flunet services and their exposed ports
kubectl get svc -l depl-mode=flunet-service

# Display flunet deployments and status
kubectl get deployments -l depl-mode=flunet-service

# Display flunet Pods and status
kubectl get pods -l depl-mode=flunet-service
```

### Inspect PVC 

```powershell
# Display Persistent Volume Claims and status
kubectl get pvc
# inspect data dir mounted inside running container 
kubectl exec deployment/flunet-minidash -- ls -l /data
kubectl exec deployment/flunet-explorer -- ls -l /data
```






