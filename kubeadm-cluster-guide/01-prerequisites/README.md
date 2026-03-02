# Step 1: Prerequisites and System Setup

Before installing any Kubernetes components, the underlying operating system and network must be properly configured. These steps must be performed on **ALL nodes** (both Control Plane and Worker nodes).

## 1. Operating System Details

This guide assumes you are using **Ubuntu 22.04 LTS**. However, the principles apply to mostly all modern Linux distributions. All commands should be run as `root` or with `sudo`.

```bash
# Switch to root to avoid typing sudo repeatedly
sudo -i
```

## 2. Disable Swap

Kubernetes requires swap to be disabled to ensure the `kubelet` can properly manage memory allocations and limits.

```bash
# Disable swap immediately
swapoff -a

# Ensure swap remains disabled after reboot (comment out the swap entry)
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

## 3. Enable IPv4 Packet Forwarding and Required Kernel Modules

The container runtime and Kubernetes networking plugins (CNI) require specific kernel modules and sysctl settings to function correctly.

### Load necessary modules

Create a configuration file to load the modules on boot:
```bash
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Load modules immediately
modprobe overlay
modprobe br_netfilter
```

### Configure sysctl parameters

Configure the network settings required for Kubernetes to route traffic correctly:
```bash
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sysctl --system
```

## 4. Set Hostnames and /etc/hosts (If no DNS is present)

Ensure each node has a unique hostname and can resolve the other nodes. 

```bash
# On the control plane node
hostnamectl set-hostname control-plane-01

# On worker node 1
hostnamectl set-hostname worker-01

# On worker node 2
hostnamectl set-hostname worker-02
```

Add the IP-to-hostname mappings on **all nodes**:
```bash
cat <<EOF >> /etc/hosts
192.168.1.100 control-plane-01
192.168.1.101 worker-01
192.168.1.102 worker-02
EOF
```
*(Replace the IPs and hostnames with your actual network configuration)*

## 5. Port Requirements

If you are running a strict firewall (like `ufw` or `firewalld`), ensure the following ports are open:

**Control Plane Node(s):**
- `6443` (TCP) - Kubernetes API server
- `2379-2380` (TCP) - etcd server client API
- `10250` (TCP) - Kubelet API
- `10259` (TCP) - kube-scheduler
- `10257` (TCP) - kube-controller-manager

**Worker Node(s):**
- `10250` (TCP) - Kubelet API
- `30000-32767` (TCP) - NodePort Services

For learning/testing setups, you can temporarily disable the firewall:
```bash
# Ubuntu
ufw disable
```

---
**Next Step:** Proceed to **[Step 2: Container Runtime Setup](../02-container-runtime/README.md)**.
