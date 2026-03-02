# Kubernetes Cluster Creation using Kubeadm

Welcome to the comprehensive guide for setting up a production-ready Kubernetes cluster using `kubeadm`. This repository contains step-by-step instructions designed to take you from bare-metal or virtual machines to a fully functioning Kubernetes cluster.

## Why Kubeadm?

`kubeadm` is the tool built by the official Kubernetes project to bootstrap minimum viable Kubernetes clusters. It handles the heavy lifting of cluster initialization, certificate generation, and component configuration while allowing you the flexibility to choose your own infrastructure, container runtime, and networking plugins.

## Architecture Overview

In this guide, we will set up a cluster with the following architecture:
- **Container Runtime:** `containerd`
- **Networking (CNI):** Calico or Flannel
- **Kubernetes Version:** Latest stable release (v1.30+)
- **OS:** Ubuntu 22.04 LTS (Recommended, but adaptable for others)

## Step-by-Step Guide

The documentation is organized logically into steps. Please follow them in order:

1. **[Prerequisites & System Setup](./01-prerequisites/README.md)**
   - Network configuration
   - Disabling Swap
   - Kernel module tuning (overlay, br_netfilter)
   - Port requirements

2. **[Container Runtime Setup](./02-container-runtime/README.md)**
   - Installing `containerd`
   - Configuring `systemd` cgroup drivers

3. **[Control Plane Initialization](./03-control-plane/README.md)**
   - Installing `kubeadm`, `kubelet`, and `kubectl`
   - Bootstrapping the cluster with `kubeadm init`
   - Installing the CNI plugin

4. **[Joining Worker Nodes](./04-worker-nodes/README.md)**
   - Adding worker capacity to the cluster
   - Node labeling and roles

5. **[Verification & Testing](./05-verification/README.md)**
   - Validating component status
   - Deploying a sample multi-tier application

## Getting Started

Start your journey by heading over to the **[Prerequisites](./01-prerequisites/README.md)** section. 

---
*Created by Usama to share Kubernetes knowledge with the community.*
