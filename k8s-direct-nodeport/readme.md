# Local Kubernetes deployment

### Examine k8s environment

```powershell
# check availabel nodes 
kubectl get nodes
# lists the storage types available in cluster
kubectl get storageclass
```

### Direct deployment (Without flunet-preproc (data service and shared volume))

```powershell

kubectl apply -f k8s-direct-nodeport/k-flunet-direct-001.yaml

kubectl delete -f k8s-direct-nodeport/k-flunet-direct-001.yaml

kubectl rollout restart deployment flunet-minidash-direct

```

http://localhost:30317

http://localhost:30318

### Check running app-stack

```powershell
# Display flunet deployments and status
kubectl get deployments -l stack=flunet
# Display flunet Pods and status
kubectl get pods -l stack=flunet
```








