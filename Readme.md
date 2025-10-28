---

# GKE SRE Playground

<p align="center">
  <img src="https://www.google.com/images/gcp-logo-64.png" alt="GCP Logo" width="60"/>
  <img src="https://www.terraform.io/assets/images/logo-terraform-main-598b1275258174f3125314f3486e2be5.png" alt="Terraform Logo" width="60"/>
  <img src="https://raw.githubusercontent.com/ansible/ansible/devel/docs/docsite/_static/images/logo_invert.png" alt="Ansible Logo" width="60"/>
  <img src="https://kubernetes.io/images/favicon.png" alt="Kubernetes Logo" width="60"/>
</p>

<p align="center">
  <a href="https://www.terraform.io/">
    <img src="https://img.shields.io/badge/Terraform-v1.x-623CE4?style=for-the-badge&logo=terraform" alt="Terraform Version">
  </a>
  <a href="https://www.ansible.com/">
    <img src="https://img.shields.io/badge/Ansible-v2.x-EE0000?style=for-the-badge&logo=ansible" alt="Ansible Version">
  </a>
  <a href="https://kubernetes.io/">
    <img src="https://img.shields.io/badge/Kubernetes-v1.25+-326CE5?style=for-the-badge&logo=kubernetes" alt="Kubernetes Version">
  </a>
  <a href="https://cloud.google.com/kubernetes-engine">
    <img src="https://img.shields.io/badge/GKE-Google%20Cloud-blue?style=for-the-badge&logo=google-cloud" alt="GKE">
  </a>
</p>

This repository is a complete, codified setup for a modern Site Reliability Engineering (SRE) playground on Google Kubernetes Engine (GKE). It uses Terraform for Infrastructure as Code (IaC) to provision a cost-effective, multi-zonal GKE cluster and Ansible to deploy a full observability and storage stack.

The goal is to provide a realistic environment for learning and practicing with the tools and patterns required for a P3 SRE role.

## Architecture

The stack is designed for high availability and cost-efficiency.

```mermaid
graph TD
    subgraph Google Cloud Platform (GCP)
        subgraph GKE Regional Cluster
            subgraph System Namespace
                Prometheus[Prometheus Server]
                Grafana[Grafana Dashboard]
                AlertManager[AlertManager]
                Vault[HashiCorp Vault]
            end
            subgraph Rook-Ceph Namespace
                CephOperator[Rook-Ceph Operator]
                CephCluster[Ceph Storage Cluster]
            end
            subgraph App Namespace
                NginxApp[Sample Nginx App]
            end
            subgraph Karpenter Namespace
                Karpenter[Karpenter Controller]
            end
            NodePool[Preemptible Node Pool]
        end
        GCLB[GCP Load Balancer]
    end

    User --> GCLB
    GCLB --> NginxApp
    Karpenter -- Manages --> NodePool
    Prometheus -- Scrapes --> NginxApp
    Grafana -- Queries --> Prometheus
    NginxApp -- Stores data on --> CephCluster
    Ansible -- Deploys --> GKE
    Terraform -- Provisions --> GKE
```

## Tech Stack

| Component              | Technology        | Purpose                                                     |
| ---------------------- | ----------------- | ----------------------------------------------------------- |
| **Cloud Provider**     | Google Cloud (GCP)| Provides the underlying infrastructure (GKE, VPC, etc.)      |
| **Orchestration**      | Google GKE        | Managed Kubernetes service for running containerized apps     |
| **IaC Provisioning**   | Terraform         | Defines and creates all cloud infrastructure (VPC, GKE)      |
| **Configuration Mgmt** | Ansible           | Deploys and configures applications inside the cluster       |
| **Package Management** | Helm              | Manages complex Kubernetes applications (Prometheus, Grafana) |
| **Observability**      | Prometheus        | Metrics collection and alerting                              |
|                        | Grafana           | Visualization and dashboarding for metrics                   |
| **Storage**            | Rook/Ceph         | Provides distributed, persistent storage for the cluster     |
| **Secrets Management** | HashiCorp Vault   | Securely stores and manages secrets                         |
| **Node Autoscaling**   | Karpenter         | Just-in-time node provisioning for Kubernetes                |

## Prerequisites

Before you begin, ensure you have the following installed and configured:

1.  **Google Cloud Account** with billing enabled and a project created.
2.  **gcloud CLI**: [Installation Guide](https://cloud.google.com/sdk/docs/install)
3.  **Terraform**: [Installation Guide](https://learn.hashicorp.com/tutorials/terraform/install-cli)
4.  **Ansible**: [Installation Guide](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
5.  **kubectl**: [Installation Guide](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
6.  **Helm**: [Installation Guide](https://helm.sh/docs/intro/install/)

## Quick Start

Get the entire stack running in a few minutes.

### 1. Clone the Repository

```bash
git clone <your-repo-url>
cd gke-terraform-ansible
```

### 2. Provision Infrastructure with Terraform

First, we'll build the cloud foundation.

```bash
# Navigate to the Terraform directory
cd terraform

# Create your variables file
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your GCP Project ID

# Initialize Terraform (downloads providers)
terraform init

# Plan the deployment (dry run)
terraform plan

# Apply the configuration (builds the infrastructure)
# This will take ~5-10 minutes
terraform apply
```

After `apply` completes, configure `kubectl` to talk to your new cluster:

```bash
gcloud container clusters get-credentials gke-dev --region us-central1
```

### 3. Deploy Applications with Ansible

Now that the cluster exists, we'll deploy all our services onto it.

```bash
# Navigate back to the root and into the Ansible directory
cd ../ansible

# Install the required Ansible collections
ansible-galaxy install -r requirements.yml

# Run the playbook to deploy everything
# This will also take several minutes
ansible-playbook playbook.yml
```

### 4. Access Your Services

Once the Ansible playbook finishes, you can access the services.

*   **Grafana**: Get the external IP and open it in your browser.
    ```bash
    kubectl get service grafana -n monitoring
    # Navigate to http://<EXTERNAL_IP>:3000
    # Login with admin / admin
    ```
*   **Sample App**: Get the external IP for the Ingress.
    ```bash
    kubectl get ingress sample-app-ingress
    # Visit the host provided in the output
    ```

## Project Structure

```
gke-terraform-ansible/
├── ansible/
│   ├── group_vars/
│   │   └── all.yml              # Global variables for Ansible
│   ├── playbooks/
│   │   └── ...                  # (Optional) Specific playbooks
│   ├── templates/
│   │   ├── ceph-cluster.yml.j2
│   │   ├── karpenter.yml.j2
│   │   ├── sample-app.yml.j2
│   │   └── vault.yml.j2
│   ├── playbook.yml             # Main Ansible playbook
│   └── requirements.yml         # Python and Ansible collection dependencies
├── terraform/
│   ├── main.tf                  # Main resource definitions (GKE, VPC)
│   ├── outputs.tf               # Outputs from Terraform (e.g., cluster IP)
│   ├── provider.tf              # Configures the GCP provider
│   ├── terraform.tfvars         # YOUR PROJECT-SPECIFIC VARIABLES
│   ├── terraform.tfvars.example # Template for your variables
│   └── variables.tf             # Variable declarations
└── README.md
```

## Cost Management

This setup is designed to be cheap, but it's not free.

*   **Preemptible Nodes**: The GKE node pool uses `e2-micro` preemptible VMs, which are significantly cheaper than standard VMs.
*   **Single Node**: The default node pool starts with a single node.
*   **Delete When Done**: To avoid charges, you **must** destroy the infrastructure when you are finished.

### Tear Down Everything

```bash
# From the terraform directory
terraform destroy
```

This will delete the GKE cluster and all associated resources, stopping all charges.