# 🎮 Deploy 2048 Game on Amazon EKS (Fargate) with AWS Load Balancer Controller

This project demonstrates how to deploy the **2048 Game** on **Amazon EKS** using **AWS Fargate** and expose the application through an **Application Load Balancer (ALB)**.

---

## Architecture

```text
                   Internet
                       │
                       ▼
        AWS Application Load Balancer (ALB)
                       │
                    Ingress
                       │
                    Service
                       │
                  Deployment
                       │
                 2048 Game Pods
                       │
                Amazon EKS Cluster
                       │
                 AWS Fargate Compute
```

---

## Prerequisites

Install the following tools before starting:

* AWS CLI
* kubectl
* eksctl
* Helm

---

## Docker Image

```text
public.ecr.aws/l6m2t8p7/docker-2048
```

---

# Step 1: Configure AWS Credentials

```bash
aws configure
```

Provide:

* AWS Access Key ID
* AWS Secret Access Key
* Region: `ap-south-1`
* Output format: `json`

---

# Step 2: Create an Amazon EKS Cluster

```bash
eksctl create cluster \
  --name game2048-demo \
  --region ap-south-1 \
  --fargate
```

---

# Step 3: Configure kubectl

Connect kubectl to the EKS cluster.

```bash
aws eks update-kubeconfig \
  --name game2048-demo \
  --region ap-south-1
```

Verify:

```bash
kubectl get nodes
```

---

# Step 4: Create Namespace

```bash
kubectl apply -f namespace.yml
```

---

# Step 5: Create a Fargate Profile

Configure the namespace to run workloads on AWS Fargate.

```bash
eksctl create fargateprofile \
  --namespace game-2048-deployment \
  --cluster game2048-demo \
  --region ap-south-1 \
  --name game2048-profile
```

---

# Step 6: Deploy the Application

Deploy Kubernetes manifests.

```bash
kubectl apply -f deploy.yaml
kubectl apply -f service.yml
kubectl apply -f ingress.yml
```

Verify:

```bash
kubectl get pods -n game-2048-deployment
kubectl get svc -n game-2048-deployment
kubectl get ingress -n game-2048-deployment
```

---

# Step 7: Configure OIDC Provider

Amazon EKS uses an OpenID Connect (OIDC) provider to enable **IAM Roles for Service Accounts (IRSA)**.

This allows Kubernetes service accounts to securely assume AWS IAM roles without storing AWS credentials inside pods.

Associate the OIDC provider:

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster game2048-demo \
  --approve
```

---

# Step 8: Download the IAM Policy

```bash
curl -o iam-policy.json \
https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.1.2/docs/install/iam_policy.json
```

---

# Step 9: Create IAM Policy

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam-policy.json
```

---

# Step 10: Create IAM Role and Kubernetes Service Account

Replace `<AWS_ACCOUNT_ID>` with your AWS Account ID.

```bash
eksctl create iamserviceaccount \
  --cluster=game2048-demo \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<AWS_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --approve
```

---

# Step 11: Install AWS Load Balancer Controller

## Add the Helm Repository

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
```

---

## Install TargetGroupBinding CRDs

```bash
kubectl apply -k \
"github.com/aws/eks-charts/stable/aws-load-balancer-controller//crds?ref=master"
```

---

## Install the Controller

Replace the VPC ID with your cluster's VPC.

```bash
helm install aws-load-balancer-controller \
eks/aws-load-balancer-controller \
-n kube-system \
--set clusterName=game2048-demo \
--set serviceAccount.create=false \
--set serviceAccount.name=aws-load-balancer-controller \
--set region=ap-south-1 \
--set vpcId=vpc-0b9e05ad24ace29a9
```

Verify:

```bash
kubectl get pods -n kube-system
```

---

# Step 12: Access the Application

Once the AWS Load Balancer Controller detects the Ingress resource, it automatically provisions an **Application Load Balancer (ALB)**.

Retrieve the ALB DNS name:

```bash
kubectl get ingress -n game-2048-deployment
```

Example output:

```text
ADDRESS
k8s-game2048-xxxxxxxx.ap-south-1.elb.amazonaws.com
```

Open the DNS name in your browser:

```text
http://<ALB-DNS-NAME>
```

The 2048 game should now be accessible through the ALB.

---

# Project Structure

```text
.
├── deploy.yaml
├── service.yml
├── ingress.yml
├── namespace.yml
├── iam-policy.json
└── README.md
```

---

# Useful Commands

### View Pods

```bash
kubectl get pods -A
```

### View Services

```bash
kubectl get svc -A
```

### View Ingress

```bash
kubectl get ingress -A
```

### View Fargate Profiles

```bash
eksctl get fargateprofile \
--cluster game2048-demo \
--region ap-south-1
```

### View IAM Service Account

```bash
kubectl get serviceaccount \
aws-load-balancer-controller \
-n kube-system
```

---

# Cleanup

Delete the EKS cluster and associated resources:

```bash
eksctl delete cluster \
--name game2048-demo \
--region ap-south-1
```

---

# Technologies Used

* Amazon EKS
* AWS Fargate
* Kubernetes
* Docker
* AWS Application Load Balancer (ALB)
* AWS IAM
* IAM Roles for Service Accounts (IRSA)
* AWS Load Balancer Controller
* Helm
* kubectl
* eksctl
* AWS CLI

---

# Outcome

After completing this project:

* Amazon EKS cluster created using AWS Fargate
* Kubernetes application deployed successfully
* AWS Load Balancer Controller configured using IRSA
* Application exposed through an internet-facing Application Load Balancer
* 2048 game accessible using the ALB DNS endpoint

