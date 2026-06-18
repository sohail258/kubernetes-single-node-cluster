# Single Node Kubernetes Cluster Setup

## Project Overview

I built a Single Node Kubernetes Cluster on Rocky Linux 9 using kubeadm and containerd.

## What I Did

- Disabled swap for Kubernetes.
- Loaded overlay and br_netfilter kernel modules.
- Configured bridge networking and IP forwarding.
- Installed containerd and enabled SystemdCgroup.
- Installed kubeadm, kubelet and kubectl.
- Initialized Kubernetes cluster using kubeadm.
- Configured kubectl using admin.conf.
- Installed Flannel CNI networking.
- Removed control-plane taint for single-node scheduling.
- Verified cluster health.
- Deployed a MySQL pod.

## Technologies Used

- Rocky Linux 9
- Kubernetes
- containerd
- kubeadm
- kubelet
- kubectl
- Flannel CNI
- MySQL

## What I Learned

- Installed and configured a Kubernetes single-node cluster using kubeadm.
- Configured containerd as the container runtime.
- Initialized the Kubernetes control plane.
- Installed Flannel CNI for pod networking.
- Managed Kubernetes nodes and pods using kubectl.
- Removed the control-plane taint to schedule workloads on a single-node cluster.
- Deployed a MySQL containerized application.
- Verified cluster health and troubleshooted pod issues.

Key Learning Outcomes
Understanding Kubernetes architecture and components.
Working with container runtimes.
Configuring Kubernetes networking.
Managing pods using kubectl.
Troubleshooting cluster setup issues.
Deploying applications on Kubernetes

Verification Commands

kubectl get nodes

kubectl get pods -A

kubectl get pods

Result
Successfully created a single-node Kubernetes cluster and deployed a MySQL pod. The cluster was verified to be in a healthy state with all required components running.

## Screenshots

### Cluster Verification

The screenshot below shows the successful deployment of the Kubernetes single-node cluster. The node is in Ready state, Flannel CNI is running, Kubernetes system pods are healthy, and the MySQL pod has been deployed successfully.

![Cluster Verification](cluster-verification.png)


