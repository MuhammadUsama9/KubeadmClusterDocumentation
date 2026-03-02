# Step 3: Control Plane Initialization

This step describes how to install the core Kubernetes components (`kubeadm`, `kubelet`, and `kubectl`) and initialize the first control plane node to form the cluster.

## 1. Install Kubernetes Components

These commands must be run on **ALL nodes** (Control Plane and Workers). While worker nodes do not run the API server, they still require `kubelet` and `kubeadm`.

### Add the Kubernetes apt repository:
```bash
# Update the apt package index and install packages needed to use the Kubernetes apt repository
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

# Download the Google Cloud public signing key
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add the appropriate Kubernetes repository (e.g., v1.30)
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

### Install `kubelet`, `kubeadm`, and `kubectl`:
```bash
sudo apt-get update
# Install the components
sudo apt-get install -y kubelet kubeadm kubectl

# Prevent them from being automatically updated by apt-get upgrade
sudo apt-mark hold kubelet kubeadm kubectl
```

## 2. Initialize the Control Plane

This command must be run **ONLY ON THE CONTROL PLANE NODE**.

The `kubeadm init` process bootstraps the Kubernetes control plane components (API server, etcd, controller-manager, scheduler). It also configures the initial certificates and kubeconfig.

```bash
# Initialize the cluster using the default network interface
# Note: The pod-network-cidr is specific to the CNI you plan to use.
# 192.168.0.0/16 is the default for Calico.
# 10.244.0.0/16 is the default for Flannel.
sudo kubeadm init --pod-network-cidr=192.168.0.0/16 --kubernetes-version=1.30.0
```

> **❗ IMPORTANT:** Output from `kubeadm init`
> 
> At the very end of the output, `kubeadm` will provide a `kubeadm join` command containing a token and certificate hash. **Copy this entire command and save it securely.** You will need it to join your worker nodes in the next step.
> 
> Example: `kubeadm join 10.0.0.10:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:1234...`

## 3. Configure `kubectl` for the Admin User

By default, `kubectl` needs a `kubeconfig` file to connect to the API server. Set this up for your non-root user (or root user if you prefer) on the **Control Plane node**.

```bash
# As a regular user (Recommended):
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Or, if running entirely as root:
export KUBECONFIG=/etc/kubernetes/admin.conf
```

Verify your connection to the cluster:
```bash
kubectl get nodes
```
*The node will show a status of "NotReady". This is expected because a networking plugin (CNI) has not been installed yet.*

## 4. Install a Pod Network Add-on (CNI)

A Container Network Interface (CNI) allows pods on different nodes to communicate with each other. You must install a pod network add-on so that your pods can communicate with each other. 

In this guide, we will use **Calico**. (Run this on the **Control Plane node**)

```bash
# Install the Tigera Calico operator and custom resource definitions
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml

# Install Calico by creating the necessary custom resource
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml
```

Wait a few minutes and check the node status again:
```bash
kubectl get nodes
# The status should eventually change to "Ready"
```

---
**Next Step:** Proceed to **[Step 4: Joining Worker Nodes](../04-worker-nodes/README.md)**.
