# eks-configure-with-terraform
```
terraform-eks/
├── README.md
├── addons.tf
├── eks.tf
├── main.tf
├── outputs.tf
├── security.tf
├── terraform.tfvars.example
└── variables.tf
```

# Production-Grade EKS Terraform Configuration

This Terraform configuration creates a production-ready Amazon EKS cluster with essential add-ons.

## Features

- **EKS Cluster** with managed node groups
- **VPC** with public/private subnets across 3 AZs
- **Security** with KMS encryption and proper security groups
- **Add-ons**:
  - AWS Load Balancer Controller
  - Cluster Autoscaler
  - Metrics Server
  - CoreDNS, kube-proxy, VPC CNI, EBS CSI Driver

## Prerequisites

- AWS CLI configured
- Terraform >= 1.0
- kubectl

## Usage

1. **Initialize Terraform**:
   ```bash
   terraform init
   ```

2. **Create terraform.tfvars**:
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   # Edit terraform.tfvars with your values
   ```

3. **Plan and Apply**:
   ```bash
   terraform plan
   terraform apply
   ```

4. **Configure kubectl**:
   ```bash
   aws eks --region <region> update-kubeconfig --name <cluster-name>
   ```

## Customization

Edit `terraform.tfvars` to customize:
- Region and cluster name
- Instance types and node group sizing
- VPC CIDR and networking
- Tags and metadata

## Security Features

- Encrypted EBS volumes
- KMS encryption for secrets
- Private subnets for worker nodes
- Security groups with minimal access
- IRSA (IAM Roles for Service Accounts)

## Cost Optimization

- Uses spot instances option (configurable)
- Cluster autoscaler for dynamic scaling
- Efficient instance types selection

## Monitoring

- CloudWatch logging enabled
- Metrics server for resource monitoring
- Ready for Prometheus/Grafana integration
