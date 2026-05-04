# EKS Cluster with Kubernetes Gateway API

A production-style AWS EKS cluster built with Terraform, using Kubernetes Gateway API for traffic routing — replacing legacy NGINX Ingress with a modern, spec-compliant alternative.

---

## Architecture Overview

```
Internet
   │
   ▼
AWS Application Load Balancer
   │
   ▼
Gateway (gateway.yaml)          ← Kubernetes Gateway API
   │
   ├──  /api/*  ──────────────► backend-service (port 8080)
   │
   └──  /       ──────────────► frontend-service (port 80)
```

**Infrastructure Stack:**
- VPC with public + private subnets across 3 AZs
- NAT Gateways per AZ for high availability
- EKS 1.33 with managed node group (private subnets)
- AWS Load Balancer Controller (Helm)
- Gateway API CRDs (Helm)

---

## Project Structure

```
eks-gateway-api/
├── terraform/
│   ├── modules/
│   │   ├── vpc/          # VPC, subnets, NAT gateways, route tables
│   │   ├── eks/          # EKS cluster, node group, Helm releases
│   │   └── iam/          # Cluster and node IAM roles
│   └── environments/
│       └── dev/          # Dev environment entry point
│           ├── main.tf
│           ├── variables.tf
│           └── outputs.tf
└── k8s/
    ├── gateway/
    │   ├── gatewayclass.yaml   # GatewayClass → AWS ALB controller
    │   ├── gateway.yaml        # Gateway with HTTP + HTTPS listeners
    │   └── httproute.yaml      # Path-based routing rules
    └── app/
        └── deployment.yaml     # Frontend + Backend deployments & services
```

---

## Prerequisites

| Tool | Version |
|------|---------|
| Terraform | >= 1.5.0 |
| AWS CLI | >= 2.x |
| kubectl | >= 1.33 |
| Helm | >= 3.x |

---

## How to Deploy

### 1. Configure AWS credentials

```bash
aws configure
# or
export AWS_PROFILE=your-profile
```

### 2. Initialize and apply Terraform

```bash
cd terraform/environments/dev

terraform init
terraform plan
terraform apply
```

This provisions:
- VPC with 3 public + 3 private subnets
- EKS 1.33 cluster
- Managed node group (t3.medium × 2)
- IAM roles for cluster and nodes
- Gateway API CRDs via Helm
- AWS Load Balancer Controller via Helm

### 3. Update kubeconfig

```bash
aws eks update-kubeconfig \
  --name eks-gateway-demo-dev \
  --region us-east-1
```

### 4. Apply Kubernetes manifests

```bash
# Deploy GatewayClass and Gateway
kubectl apply -f k8s/gateway/gatewayclass.yaml
kubectl apply -f k8s/gateway/gateway.yaml

# Deploy app workloads
kubectl apply -f k8s/app/deployment.yaml

# Apply HTTPRoute (after pods are running)
kubectl apply -f k8s/gateway/httproute.yaml
```

### 5. Verify

```bash
# Check Gateway status
kubectl get gateway main-gateway

# Check HTTPRoute
kubectl get httproute demo-app-route

# Check pods
kubectl get pods

# Get ALB DNS name
kubectl get gateway main-gateway -o jsonpath='{.status.addresses[0].value}'
```

---

## Why Gateway API over NGINX Ingress?

| Feature | NGINX Ingress | Gateway API |
|--------|--------------|-------------|
| Role separation | ❌ Single resource | ✅ GatewayClass / Gateway / HTTPRoute |
| Header-based routing | Limited | ✅ Native |
| Traffic weighting | Annotation-based | ✅ Spec-level |
| Multi-team support | ❌ Cluster-wide | ✅ Namespace-scoped routes |
| Future-proof | Deprecated path | ✅ Kubernetes standard |

---

## Key Design Decisions

**Private node group** — Worker nodes live in private subnets. Only the ALB is internet-facing, reducing the attack surface.

**NAT Gateway per AZ** — Ensures outbound connectivity even if one AZ goes down. Slightly higher cost, much better reliability.

**Modular Terraform** — VPC, IAM, and EKS are separate modules so each can be versioned, tested, and reused independently.

**Path-based routing via HTTPRoute** — `/api/*` goes to the backend service; `/` goes to frontend. No annotations, no NGINX-specific config — pure Kubernetes Gateway API spec.

---

## Cleanup

```bash
kubectl delete -f k8s/
cd terraform/environments/dev
terraform destroy
```

---

## Author

**Nishant Bhardwaj**
DevOps Engineer | [linkedin.com/in/connecttonishant](https://linkedin.com/in/connecttonishant) | linktonishant@gmail.com
