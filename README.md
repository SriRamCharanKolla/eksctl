# 🚀 Amazon EKS Cluster Management with `eksctl`

This repository provides declarative configuration files and a comprehensive, production-ready command reference for provisioning, scaling, managing, and tearing down Amazon EKS clusters using the official `eksctl` and `aws` CLIs.

---

## 📑 Table of Contents
1. [Prerequisites & Environment Setup](#1-prerequisites--environment-setup)
2. [Cluster Configuration (`eks.yaml`)](#2-cluster-configuration-eksyaml)
3. [Cluster Creation (Declarative & Imperative)](#3-cluster-creation)
4. [Connecting to Cluster (`kubeconfig`)](#4-connecting-to-cluster-kubeconfig)
5. [NodeGroup Scaling & Capacity Management](#5-nodegroup-scaling--capacity-management)
6. [Creating & Deleting NodeGroups](#6-creating--deleting-nodegroups)
7. [IAM OIDC Provider & Addons](#7-iam-oidc-provider--addons)
8. [Cluster Teardown & Deletion](#8-cluster-teardown--deletion)
9. [Common Errors & Troubleshooting](#9-common-errors--troubleshooting)

---

## 1. Prerequisites & Environment Setup

Verify that all required CLI tools and AWS credentials are installed and configured:

```bash
# 1. Verify CLI tools are installed
eksctl version
kubectl version --client
aws --version

# 2. Verify active AWS IAM identity and region
aws sts get-caller-identity
aws configure get region
```

---

## 2. Cluster Configuration (`eks.yaml`)

Our declarative cluster configuration uses **AWS Spot Instances** to achieve 70–80% cloud cost savings for development and practice:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig

metadata:
  name: roboshop
  region: us-east-1

managedNodeGroups:
- name: spot
  instanceTypes: ["c3.large","c4.large","c5.large","c5d.large","c5n.large","c5a.large"]
  spot: true
  desiredCapacity: 2
```

---

## 3. Cluster Creation

### A. Declarative Creation using Config File (Recommended)
```bash
# Navigate to the eksctl repository directory
cd ~/eksctl

# Create cluster (takes approximately 15–20 minutes)
eksctl create cluster --config-file=eks.yaml
```

### B. Imperative Creation via CLI Flags
```bash
eksctl create cluster \
  --name roboshop \
  --region us-east-1 \
  --nodegroup-name spot \
  --node-type c5.large \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4 \
  --spot \
  --managed
```

### C. Check Cluster Status
```bash
# List all EKS clusters in the region
eksctl get cluster --region us-east-1
aws eks list-clusters --region us-east-1

# Describe specific cluster details
eksctl get cluster --name roboshop --region us-east-1
aws eks describe-cluster --name roboshop --region us-east-1
```

---

## 4. Connecting to Cluster (`kubeconfig`)

After the cluster is created, generate or update the local `~/.kube/config` context:

```bash
# Update kubeconfig for current user (e.g., ec2-user)
aws eks update-kubeconfig --region us-east-1 --name roboshop

# Verify cluster connectivity and worker nodes
kubectl cluster-info
kubectl get nodes -o wide
```

---

## 5. NodeGroup Scaling & Capacity Management

### A. List NodeGroups
```bash
eksctl get nodegroup --cluster roboshop --region us-east-1
```

### B. Scale Down to 0 Nodes (Stop EC2 Costs)
To stop all EC2 worker node billing while keeping the EKS Control Plane active:
```bash
# IMPORTANT: You must pass --nodes-min=0 when scaling down to 0
eksctl scale nodegroup --cluster=roboshop --name=spot --nodes=0 --nodes-min=0
```

### C. Scale Up Worker Nodes
When ready to resume work, scale the capacity back up:
```bash
# Scale to desired: 2, min: 1, max: 4
eksctl scale nodegroup --cluster=roboshop --name=spot --nodes=2 --nodes-min=1 --nodes-max=4
```

### D. Adjust Min & Max Boundaries Only
```bash
# Update Minimum capacity
eksctl scale nodegroup --cluster=roboshop --name=spot --nodes-min=2

# Update Maximum capacity
eksctl scale nodegroup --cluster=roboshop --name=spot --nodes-max=6
```

---

## 6. Creating & Deleting NodeGroups

### A. Add a New On-Demand NodeGroup
```bash
eksctl create nodegroup \
  --cluster roboshop \
  --region us-east-1 \
  --name ondemand-ng \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4
```

### B. Drain Worker Nodes (Maintenance & Eviction)
Safely evict all Pods from a NodeGroup before termination:
```bash
eksctl drain nodegroup --cluster=roboshop --name=spot --region=us-east-1
```

### C. Delete a Specific NodeGroup (Without Deleting Cluster)
```bash
eksctl delete nodegroup --cluster=roboshop --name=spot --region=us-east-1 --approve
```

---

## 7. IAM OIDC Provider & Addons

Enable IAM Roles for Service Accounts (IRSA) and install core cluster addons:

```bash
# 1. Enable IAM OIDC Provider
eksctl utils associate-iam-oidc-provider --cluster roboshop --region us-east-1 --approve

# 2. View active addons
eksctl get addon --cluster roboshop --region us-east-1

# 3. Install AWS EBS CSI Driver (Required for PersistentVolumes)
eksctl create addon --name aws-ebs-csi-driver --cluster roboshop --region us-east-1 --force
```

---

## 8. Cluster Teardown & Deletion

> [!WARNING]
> Deleting the cluster will permanently delete the Control Plane, Worker Nodes, IAM roles, and CloudFormation stacks. Always delete Kubernetes `LoadBalancer` services first to avoid orphaned AWS ALBs/NLBs.

```bash
# Step 1: Delete all Kubernetes Services (releases AWS Load Balancers)
kubectl delete svc --all --all-namespaces

# Step 2: Delete EKS cluster using config file (Recommended)
eksctl delete cluster --config-file=eks.yaml --wait

# OR Delete by name & region
eksctl delete cluster --name roboshop --region us-east-1 --wait
```

---

## 9. Common Errors & Troubleshooting

### 1. `InvalidParameterException: Minimum capacity X can't be greater than desired size 0`
* **Cause:** AWS AutoScaling does not allow `desiredCapacity: 0` while `minSize` is greater than 0.
* **Fix:** Always supply `--nodes-min=0` when scaling to 0:
  ```bash
  eksctl scale nodegroup --cluster=roboshop --name=spot --nodes=0 --nodes-min=0
  ```

### 2. `failed to download openapi: connection refused (localhost:8080)`
* **Cause:** `kubectl` does not have cluster credentials in `~/.kube/config`.
* **Fix:** Update kubeconfig via AWS CLI:
  ```bash
  aws eks update-kubeconfig --region us-east-1 --name roboshop
  kubectl get nodes
  ```
