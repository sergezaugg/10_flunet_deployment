# Local Kubernetes direct deployment 

- ! This is NOT primary intended deployment form for kubernetes!

### Examine k8s environment

```powershell
# check availabel nodes 
kubectl get nodes


```

### Direct deployment (Without flunet-preproc (data service and shared volume))

```powershell

kubectl apply -f k8s-direct-nodeport/k-flunet-direct-nodeport.yaml

# scale up or down
kubectl scale deployment -l depl-mode=flunet-direct --replicas=0
kubectl scale deployment -l depl-mode=flunet-direct --replicas=2

kubectl delete -f k8s-direct-nodeport/k-flunet-direct-nodeport.yaml

kubectl rollout restart deployment flunet-minidash-direct
kubectl rollout restart deployment flunet-explorer-direct
```


### Check running apps

http://localhost:30317

http://localhost:30318


```powershell

kubectl get deployments

# Display flunet deployments and status
kubectl get deployments -l depl-mode=flunet-direct

# Display flunet Pods and status
kubectl get pods -l depl-mode=flunet-direct

# get exposed ports 
kubectl get services --field-selector spec.type=NodePort -l depl-mode=flunet-direct

```








