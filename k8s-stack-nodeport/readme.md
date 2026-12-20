# Local Kubernetes deployment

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
kubectl apply -f k8s-stack-nodeport/k-flunet-stack-nodeport-003.yaml
 
# scale up or down
kubectl scale deployment -l stack=flunet --replicas=0
kubectl scale deployment -l stack=flunet --replicas=2

# Stop all FluNet application Pods
# kubectl delete -f k8s-stack-nodeport/k-flunet-stack-nodeport-003.yaml
```

http://localhost:30218

http://localhost:30217

### Check running app-stack

```powershell
# Display flunet services and their exposed ports
kubectl get svc -l stack=flunet
# Display flunet deployments and status
kubectl get deployments -l stack=flunet
# Display flunet Pods and status
kubectl get pods -l stack=flunet
```

### Inspect PVC 

```powershell
# Display Persistent Volume Claims and status
kubectl get pvc
# inspect data dir mounted inside running container 
kubectl exec deployment/flunet-minidash -- ls -l /data
kubectl exec deployment/flunet-explorer -- ls -l /data
```






