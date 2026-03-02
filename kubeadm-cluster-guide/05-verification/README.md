# Step 5: Verification and Testing

Congratulations! If you have reached this step, you possess a fully functional Kubernetes cluster deployed via `kubeadm`. 

This section covers basic commands to verify cluster health and how to deploy a sample application to prove everything is working correctly.

## 1. Verify Cluster Health

Run these commands from the **Control Plane Node** (or anywhere you have configured `kubectl`).

### Check Node Status
Ensure all nodes are listed and have a status of `Ready`:
```bash
kubectl get nodes -o wide
```

### Check System Pods
Ensure all core Kubernetes components (like the API server, scheduler, coreDNS) and the CNI (Calico/Flannel) are running properly in the `kube-system` namespace.
```bash
kubectl get pods -n kube-system
```
*All pods should have a status of `Running` or `Completed`.*

## 2. Deploy a Sample Application

To truly test our cluster (including networking and DNS), we'll deploy an Nginx web server, expose it via a service, and verify we can access it over the network.

### Create a Deployment
Deploy 3 replicas of an Nginx web server:
```bash
kubectl create deployment nginx-web --image=nginx --replicas=3
```

Check the status of the rollout:
```bash
kubectl get pods
```

### Expose the Deployment Status
Now, expose the Nginx deployment via a `NodePort` service so it can be accessed from outside the cluster.

```bash
kubectl expose deployment nginx-web --type=NodePort --port=80
```

### Verify Service and Access
Get the randomly assigned port to use:
```bash
kubectl get svc nginx-web
```

The output will look similar to this:
```bash
NAME        TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-web   NodePort   10.96.123.456   <none>        80:31456/TCP   1m
```

In this example, Nginx is exposed on port **`31456`**.

Test access to the service by curling the IP address of any your **Worker Nodes** on that specific NodePort:

```bash
curl http://<Worker-Node-IP>:31456
```

You should see the raw HTML of the *"Welcome to nginx!"* default page. If you see this, your pod networking, kube-proxy routing, and node firewall configurations are functioning correctly!

## Final Thoughts

Your cluster is ready for workloads! Here are a few recommended next steps:
1. Setup a persistent storage provisioner (like Rook-Ceph, NFS, or cloud block storage).
2. Install an Ingress Controller (like Nginx Ingress or Traefik) for HTTP/HTTPS routing.
3. Install Helm to manage applications.
4. Setup monitoring (Prometheus/Grafana) and logging (Elasticsearch/Fluentd/Kibana or Loki).

---
*Happy clustering!*
