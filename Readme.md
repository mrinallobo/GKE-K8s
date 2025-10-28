# GKE SRE Playground

This repository is a complete setup for a Site Reliability Engineering (SRE) playground on Google Kubernetes Engine (GKE). It uses Terraform to provision infrastructure and Ansible to deploy applications.

The goal is to provide a realistic environment for learning and practicing SRE tools and patterns.

## Architecture

The stack includes:

- GKE Regional Cluster with preemptible nodes
- Prometheus for metrics collection
- Grafana for visualization
- AlertManager for alerts
- HashiCorp Vault for secrets management
- Rook-Ceph for distributed storage
- Karpenter for node autoscaling
- Sample Nginx application

## Tech Stack

- Cloud Provider: Google Cloud (GCP)
- Orchestration: Google GKE
- IaC Provisioning: Terraform
- Configuration Management: Ansible
- Package Management: Helm
- Observability: Prometheus and Grafana
- Storage: Rook/Ceph
- Secrets Management: HashiCorp Vault
- Node Autoscaling: Karpenter

## Prerequisites

Install and configure the following:

1. Google Cloud Account with billing enabled
2. gcloud CLI
3. Terraform
4. Ansible
5. kubectl
6. Helm

## Quick Start

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd gke-terraform-ansible
```

### 2. Provision Infrastructure with Terraform

```bash
cd terraform

cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your GCP Project ID

terraform init
terraform plan
terraform apply
```

Configure kubectl:

```bash
gcloud container clusters get-credentials gke-dev --region us-central1
```

### 3. Deploy Applications with Ansible

```bash
cd ../ansible

ansible-galaxy install -r requirements.yml
ansible-playbook playbook.yml
```

### 4. Access Your Services

Grafana:

```bash
kubectl get service grafana -n monitoring
# Navigate to http://<EXTERNAL_IP>:3000
# Login with admin / admin
```

Sample App:

```bash
kubectl get ingress sample-app-ingress
```

## Project Structure

```
gke-terraform-ansible/
├── ansible/
│   ├── group_vars/
│   │   └── all.yml
│   ├── playbooks/
│   ├── templates/
│   │   ├── ceph-cluster.yml.j2
│   │   ├── karpenter.yml.j2
│   │   ├── sample-app.yml.j2
│   │   └── vault.yml.j2
│   ├── playbook.yml
│   └── requirements.yml
├── terraform/
│   ├── main.tf
│   ├── outputs.tf
│   ├── provider.tf
│   ├── terraform.tfvars
│   ├── terraform.tfvars.example
│   └── variables.tf
└── README.md
```

## Cost Management

This setup uses preemptible e2-micro VMs to minimize costs. The default configuration starts with a single node.

To avoid charges, destroy the infrastructure when finished:

```bash
cd terraform
terraform destroy
```