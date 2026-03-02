# Step 2: Container Runtime Setup (`containerd`)

Kubernetes requires a container runtime to be installed on every node in the cluster so that Pods can run there. Starting with Kubernetes v1.24, Docker (`dockershim`) is no longer supported directly. The recommended modern runtime is **`containerd`**.

## 1. Install containerd

These commands should be run on **ALL nodes** (Control Plane and Workers).

### Update repositories and install dependencies:
```bash
# Update local package index
apt-get update

# Install necessary packages for HTTPS repositories
apt-get install -y ca-certificates curl gnupg lsb-release
```

### Add the Docker (containerd) official GPG key and repository:
```bash
# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Set up the repository
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install the runtime:
```bash
apt-get update
# Install containerd only (do not install docker-ce)
apt-get install -y containerd.io
```

## 2. Configure containerd with systemd cgroup driver

Kubernetes uses `systemd` extensively for process management. It is highly recommended that `containerd` is configured to use the `systemd` cgroup driver (`SystemdCgroup = true`). This ensures that the `kubelet` and container runtime use the same cgroup manager. Failure to do so can lead to instability under resource pressure.

### Generate the default containerd configuration:
```bash
# Create the default directory if it doesn't exist
mkdir -p /etc/containerd

# Generate the default configuration file
containerd config default | tee /etc/containerd/config.toml
```

### Edit the configuration to enable systemd cgroups:
```bash
# Use sed to quickly update the config file
sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml
```

### Restart containerd to apply changes:
```bash
# Enable containerd to start on boot
systemctl enable containerd

# Restart the service
systemctl restart containerd

# Verify the status
systemctl status containerd
```
*(Ensure the output shows the service as "active (running)")*

---
**Next Step:** Proceed to **[Step 3: Control Plane Initialization](../03-control-plane/README.md)**.
