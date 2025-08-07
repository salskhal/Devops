# Level 2: Intermediate Automation & Orchestration
**Duration**: Months 3-4  
**Difficulty**: Intermediate  
**Prerequisites**: Level 1 completion

## 🎯 Learning Objectives

By the end of Level 2, you will:
- Master Kubernetes container orchestration
- Implement Infrastructure as Code with Terraform
- Build advanced CI/CD pipelines with GitOps
- Automate configuration management at scale
- Design resilient, self-healing systems

## 📚 Core Technologies

- **Kubernetes**: Pod management, Services, Deployments, StatefulSets
- **Terraform**: Infrastructure provisioning, State management, Modules
- **Ansible**: Configuration management, Playbooks, Roles
- **GitOps**: ArgoCD, Flux, Automated deployments
- **Service Mesh**: Istio basics, Traffic management
- **Advanced CI/CD**: Multi-environment pipelines, Blue-green deployments

---

## 🛠️ Project 1: Kubernetes Mastery Workshop

**Duration**: Week 1-2  
**Objective**: Master Kubernetes orchestration for production workloads

### Project Overview
Deploy and manage a complex microservices application on Kubernetes with proper scaling, networking, and storage management.

### Hands-on Tasks

#### Task 1.1: Cluster Setup and Configuration
```bash
# Set up local Kubernetes cluster with kind
cat > kind-config.yaml << 'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  kubeadmConfigPatches:
  - |
    kind: InitConfiguration
    nodeRegistration:
      kubeletExtraArgs:
        node-labels: "ingress-ready=true"
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    protocol: TCP
- role: worker
- role: worker
- role: worker
EOF

kind create cluster --config=kind-config.yaml --name=devops-cluster

# Install essential cluster components
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Install metrics server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

#### Task 1.2: Microservices Deployment
```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: microservices
  labels:
    name: microservices
---
# frontend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: microservices
  labels:
    app: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "50m"
          limits:
            memory: "128Mi"
            cpu: "100m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        volumeMounts:
        - name: config
          mountPath: /etc/nginx/conf.d
      volumes:
      - name: config
        configMap:
          name: frontend-config
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: microservices
spec:
  selector:
    app: frontend
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
```

### Assessment Criteria
- [ ] Deploy multi-tier application with proper resource management
- [ ] Implement auto-scaling and load balancing
- [ ] Configure persistent storage for stateful services
- [ ] Set up ingress with SSL termination
- [ ] Implement network policies for security

### Deliverables
- Complete Kubernetes manifests for microservices application
- Auto-scaling configuration with HPA
- Network security policies
- SSL-enabled ingress configuration

---

## 🛠️ Project 2: Infrastructure as Code with Terraform

**Duration**: Week 2-3  
**Objective**: Master Infrastructure as Code principles with advanced Terraform patterns

### Project Overview
Build a complete cloud infrastructure using Terraform modules, remote state management, and multi-environment deployments.

### Hands-on Tasks

#### Task 2.1: Terraform Project Structure
```hcl
# environments/dev/main.tf
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.16"
    }
  }
  
  backend "s3" {
    bucket         = "mycompany-terraform-state-dev"
    key            = "infrastructure/terraform.tfstate"
    region         = "us-west-2"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}

provider "aws" {
  region = var.aws_region
  
  default_tags {
    tags = {
      Environment = var.environment
      Project     = var.project_name
      ManagedBy   = "Terraform"
    }
  }
}

# Local values for environment-specific configuration
locals {
  environment = "dev"
  project_name = "myapp"
  
  vpc_cidr = "10.0.0.0/16"
  availability_zones = ["us-west-2a", "us-west-2b", "us-west-2c"]
  
  eks_config = {
    cluster_version = "1.24"
    node_groups = {
      general = {
        instance_types = ["t3.medium"]
        min_size      = 1
        max_size      = 3
        desired_size  = 2
      }
    }
  }
}

# VPC Module
module "vpc" {
  source = "../../modules/vpc"
  
  environment        = local.environment
  project_name      = local.project_name
  vpc_cidr          = local.vpc_cidr
  availability_zones = local.availability_zones
}

# EKS Module
module "eks" {
  source = "../../modules/eks"
  
  environment    = local.environment
  project_name   = local.project_name
  vpc_id         = module.vpc.vpc_id
  subnet_ids     = module.vpc.private_subnet_ids
  cluster_config = local.eks_config
}
```

### Assessment Criteria
- [ ] Create reusable Terraform modules with proper abstractions
- [ ] Implement remote state management with locking
- [ ] Set up multi-environment deployments with variable management
- [ ] Configure proper resource tagging and naming conventions
- [ ] Implement security best practices in infrastructure code

### Deliverables
- Complete Terraform module library
- Multi-environment infrastructure configurations
- Automated deployment scripts
- Infrastructure documentation and diagrams

---

## 🛠️ Project 3: Advanced CI/CD with GitOps

**Duration**: Week 3-4  
**Objective**: Implement GitOps workflows with advanced CI/CD patterns

### Project Overview
Build a complete GitOps pipeline using ArgoCD with multi-environment promotions, automated testing, and rollback capabilities.

### Hands-on Tasks

#### Task 3.1: GitOps Repository Structure
```
gitops-repo/
├── applications/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── infrastructure/
│   ├── argocd/
│   ├── monitoring/
│   └── ingress/
└── manifests/
    ├── base/
    └── overlays/
        ├── dev/
        ├── staging/
        └── prod/
```

```yaml
# applications/dev/myapp.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/company/gitops-repo
    targetRevision: HEAD
    path: manifests/overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: myapp-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
    - PrunePropagationPolicy=foreground
    - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  revisionHistoryLimit: 10
```

### Assessment Criteria
- [ ] Implement complete GitOps workflow with ArgoCD
- [ ] Set up multi-environment promotion pipeline
- [ ] Configure automated testing and security scanning
- [ ] Implement proper rollback and recovery mechanisms
- [ ] Set up monitoring and alerting for deployments

### Deliverables
- Complete GitOps repository structure
- ArgoCD application configurations
- Advanced CI/CD pipeline with promotion workflow
- Deployment monitoring and alerting setup

---

## 🛠️ Project 4: Configuration Management with Ansible

**Duration**: Week 4-5  
**Objective**: Master configuration management and automation at scale

### Project Overview
Build a comprehensive Ansible automation framework for server provisioning, application deployment, and ongoing maintenance.

### Hands-on Tasks

#### Task 4.1: Ansible Project Structure
```
ansible/
├── inventories/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── roles/
│   ├── common/
│   ├── docker/
│   ├── kubernetes/
│   ├── monitoring/
│   └── security/
├── playbooks/
├── group_vars/
├── host_vars/
└── ansible.cfg
```

```yaml
# inventories/dev/hosts.yml
all:
  children:
    webservers:
      hosts:
        web01:
          ansible_host: 10.0.1.10
          ansible_user: ubuntu
        web02:
          ansible_host: 10.0.1.11
          ansible_user: ubuntu
      vars:
        nginx_worker_processes: 2
        nginx_worker_connections: 1024
    
    databases:
      hosts:
        db01:
          ansible_host: 10.0.2.10
          ansible_user: ubuntu
          postgres_version: 13
        db02:
          ansible_host: 10.0.2.11
          ansible_user: ubuntu
          postgres_version: 13
      vars:
        postgres_max_connections: 100
        postgres_shared_buffers: 256MB
```

### Assessment Criteria
- [ ] Create comprehensive Ansible roles for infrastructure management
- [ ] Implement idempotent playbooks with proper error handling
- [ ] Set up inventory management for multiple environments
- [ ] Configure advanced deployment patterns (rolling updates, blue-green)
- [ ] Implement proper secret management with Ansible Vault

### Deliverables
- Complete Ansible automation framework
- Reusable roles for common infrastructure components
- Multi-environment inventory configurations
- Advanced deployment playbooks with rollback capabilities

---

## 🛠️ Project 5: Service Mesh and Advanced Networking

**Duration**: Week 5-6  
**Objective**: Implement service mesh architecture with advanced traffic management

### Project Overview
Deploy Istio service mesh to manage microservices communication with advanced traffic routing, security policies, and observability.

### Hands-on Tasks

#### Task 5.1: Istio Installation and Configuration
```bash
# Install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio with demo profile
istioctl install --set values.defaultRevision=default

# Enable automatic sidecar injection
kubectl label namespace microservices istio-injection=enabled

# Install Istio addons
kubectl apply -f samples/addons/
```

```yaml
# istio-config/gateway.yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: microservices-gateway
  namespace: microservices
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - myapp.example.com
    tls:
      httpsRedirect: true
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: myapp-tls
    hosts:
    - myapp.example.com
```

### Assessment Criteria
- [ ] Successfully deploy and configure Istio service mesh
- [ ] Implement advanced traffic management with canary deployments
- [ ] Configure comprehensive security policies with mTLS
- [ ] Set up distributed tracing and observability
- [ ] Demonstrate traffic routing and fault injection capabilities

### Deliverables
- Complete Istio service mesh configuration
- Traffic management policies for canary deployments
- Security policies with mTLS and authorization
- Observability setup with metrics, logs, and traces

---

## 🎯 Level 2 Assessment & Portfolio

### Final Project: Production-Ready Microservices Platform
Integrate all Level 2 skills to create a comprehensive microservices platform:

1. **Kubernetes Orchestration**: Multi-tier application with auto-scaling
2. **Infrastructure as Code**: Complete Terraform modules for multi-environment deployment
3. **GitOps Pipeline**: Automated CI/CD with ArgoCD and promotion workflows
4. **Configuration Management**: Ansible automation for infrastructure and applications
5. **Service Mesh**: Istio implementation with advanced traffic management

### Portfolio Requirements
- [ ] Architecture documentation with detailed diagrams
- [ ] Complete automation scripts and configurations
- [ ] Security implementation and compliance documentation
- [ ] Performance testing and optimization reports
- [ ] Disaster recovery and backup procedures

### Skills Validation
By completing Level 2, you should be able to:
- ✅ Design and implement Kubernetes-based container orchestration
- ✅ Build Infrastructure as Code with Terraform modules
- ✅ Implement GitOps workflows with automated deployments
- ✅ Automate configuration management at scale with Ansible
- ✅ Deploy and manage service mesh architectures

**Ready for Level 3?** You now have the skills to tackle advanced architecture and security challenges!

---

*Next: [Level 3 - Advanced Architecture & Security](./level-3-architecture.md)*