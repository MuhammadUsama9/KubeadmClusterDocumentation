# Step 4: Worker Node Configuration

With the Control Plane running and the CNI installed, you are ready to expand your cluster by adding Worker Nodes.

## Prerequisites

Before proceeding, ensure you have completed **Step 1 (System Setup)** and **Step 2 (Container Runtime Setup)** on **ALL** of your intended Worker Nodes. Also, make sure that `kubeadm`, `kubelet`, and `kubectl` are installed on them as well (from **Step 3**).

## 1. Get the Join Token and Hash

To add a new node, you need a discovery token and a CA certificate hash. If you saved the output from the `kubeadm init` command at the end of Step 3, you are ready to proceed.

If you **lost or forgot to save** the join command, you can generate a new one at any time by running this command **on the Control Plane Node**:

```bash
kubeadm token create --print-join-command
```

This will output something like:
```bash
kubeadm join 10.0.0.10:6443 --token abcdef.0123456789abcdef --discovery-token-ca-cert-hash sha256:1234abcd5678efgh...
```

## 2. Join the Worker Nodes

Log into each of your **Worker Nodes** as root (`sudo -i`) and run the `kubeadm join` command you acquired in the previous step.

```bash
# Example join command
sudo kubeadm join 10.0.0.10:6443 --token abcdef.0123456789abcdef \
        --discovery-token-ca-cert-hash sha256:1234abcd5678efgh...
```

The output will confirm that `kubelet` has started and the node is joining the cluster.

## 3. Verify the Nodes

Switch back to the **Control Plane Node** (where `kubectl` is configured) to verify that the worker nodes have joined the cluster successfully.

```bash
kubectl get nodes
```

The status should initially be `NotReady`, but will transition to `Ready` within a few minutes as the CNI daemonsets are deployed to the new nodes, and networking is established.

## 4. (Optional) Label Worker Nodes

It is good practice to assign roles to your nodes so you can easily identify them. Since `kubeadm` assigns the `control-plane` role automatically, you can manually assign a role to the worker nodes to keep your cluster organized.

Run this command **on the Control Plane Node**:
```bash
# Label entirely the nodes 
kubectl label node worker-01 node-role.kubernetes.io/worker=worker
kubectl label node worker-02 node-role.kubernetes.io/worker=worker

# Verify the changes
kubectl get nodes
```

---
**Next Step:** Proceed to the final phase, **[Step 5: Verification & Testing](../05-verification/README.md)**.
