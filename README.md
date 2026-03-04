# CI/CD Pipeline with Jenkins, Terraform, ECR, Helm, and Argo CD

A complete, production-ready CI/CD infrastructure using modern DevOps tools to automate the deployment of a Django application on Kubernetes.

This project demonstrates a comprehensive CI/CD pipeline that:

- **Automatically builds** Docker images for the Django application using Kaniko
- **Pushes images** to Amazon ECR (Elastic Container Registry)
- **Updates Helm charts** with the correct image tags in Git
- **Synchronizes deployments** via Argo CD by detecting Git changes

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline Flow                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  1. Developer push to Git                                   │
│     ↓                                                        │
│  2. Jenkins detects changes                                 │
│     ↓                                                        │
│  3. Build & Push Docker Image → ECR                         │
│     ↓                                                        │
│  4. Update Helm Chart → Git                                 │
│     ↓                                                        │
│  5. Argo CD detects changes                                 │
│     ↓                                                        │
│  6. Sync → Deploy to Kubernetes                             │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

```
Project/
├── main.tf                          # Main Terraform configuration
├── modules.tf                       # Module definitions
├── variables.tf                     # Input variables
├── outputs.tf                       # Output values
├── backend.tf                       # Backend configuration
├── terraform.tfvars                 # Default variable values
├── Jenkinsfile                      # Jenkins pipeline definition
│
├── modules/
│   ├── s3-backend/                  # S3 + DynamoDB for state management
│   │   ├── s3.tf
│   │   ├── dynamodb.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── vpc/                         # VPC, subnets, gateways
│   │   ├── vpc.tf
│   │   ├── routes.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ecr/                         # ECR repository
│   │   ├── ecr.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── eks/                         # EKS cluster
│   │   ├── eks.tf
│   │   ├── aws_ebs_csi_driver.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── jenkins/                     # Jenkins Helm installation
│   │   ├── providers.tf
│   │   ├── jenkins.tf
│   │   ├── variables.tf
│   │   ├── values.yaml
│   │   └── outputs.tf
│   │
│   └── argo_cd/                     # Argo CD Helm installation
│       ├── providers.tf
│       ├── jenkins.tf
│       ├── variables.tf
│       ├── values.yaml
│       ├── outputs.tf
│       └── charts/
│           ├── Chart.yaml
│           ├── values.yaml
│           └── templates/
│               ├── application.yaml
│               └── repository.yaml
│
└── charts/
    └── django-app/                  # Django application Helm chart
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── deployment.yaml
            ├── service.yaml
            ├── hpa.yaml
            ├── configmap.yaml
            ├── _serviceaccount.yaml
            └── _helpers.tpl
```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Terraform** >= 1.0
- **AWS CLI** with configured credentials
- **kubectl** >= 1.28
- **Helm** >= 3.10
- **Git**
- AWS Account with appropriate IAM permissions

### Required AWS Permissions

Your AWS IAM user/role should have permissions for:

- EC2 (VPC, Subnets, Security Groups, NAT)
- EKS (Cluster, Node Groups)
- ECR (Repository)
- S3 (Bucket operations)
- DynamoDB (Table operations)
- IAM (Roles, Policies)

### AWS Credentials Configuration

```bash
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

Or use:

```bash
aws configure
```

## Installation & Deployment

### Step 1: Initial Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/lesson-8-9.git
   cd lesson-8-9
   git checkout lesson-8-9
   ```

2. **Prepare environment variables:**

   ```bash
   # Create a .env file (never commit to Git)
   cat > .env << 'EOF'
   export TF_VAR_jenkins_admin_password="your-secure-password"
   export TF_VAR_docker_username="your-docker-username"
   export TF_VAR_docker_password="your-docker-token"
   export TF_VAR_docker_email="your-email@example.com"
   export TF_VAR_argocd_admin_password="your-secure-password"
   export TF_VAR_django_app_repo="https://github.com/your-username/django-app.git"
   EOF

   source .env
   ```

### Step 2: Create S3 Backend (First Time Only)

Before initializing Terraform with remote state, you need to create the S3 bucket and DynamoDB table locally:

```bash
# Create a temporary local backend
cat > backend-init.tf << 'EOF'
terraform {
  backend "local" {
    path = "terraform.tfstate.local"
  }
}
EOF

# Initialize and apply only the S3 backend module
terraform init
terraform apply -target=module.s3_backend

# Retrieve the bucket and table names
STATE_BUCKET=$(terraform output -raw s3_bucket_id)
STATE_TABLE=$(terraform output -raw dynamodb_table_name)

# Remove the local backend file
rm backend-init.tf
```

### Step 3: Configure Remote Backend

```bash
# Re-initialize with remote backend
terraform init \
  -backend-config="bucket=${STATE_BUCKET}" \
  -backend-config="dynamodb_table=${STATE_TABLE}"

# Confirm "yes" to migrate state to S3
```

### Step 4: Apply Terraform Configuration

```bash
# Validate configuration
terraform validate

# Plan changes
terraform plan -out=tfplan

# Apply infrastructure
terraform apply tfplan
```

This will create:

- VPC with public and private subnets
- EKS cluster with auto-scaling node groups
- ECR repository for Docker images
- Jenkins installation on the cluster
- Argo CD installation on the cluster

Expected output example:

```
Apply complete! Resources: 150 added, 0 changed, 0 destroyed.

Outputs:

eks_cluster_endpoint = "https://xxx.eks.region.amazonaws.com"
ecr_repository_url = "xxx.dkr.ecr.us-east-1.amazonaws.com/django-app"
jenkins_service_name = "jenkins-controller"
argocd_namespace = "argocd"
```

### Step 5: Access Kubernetes Cluster

```bash
# Update kubeconfig
aws eks update-kubeconfig \
  --name cicd-pipeline-eks \
  --region us-east-1

# Verify cluster access
kubectl get nodes
```

## Testing the Jenkins Job

### Access Jenkins

```bash
# Get Jenkins service endpoint
kubectl port-forward -n jenkins svc/jenkins-controller 8080:80 &

# Open in browser: http://localhost:8080
```

### Jenkins Credentials

```bash
# Get admin password
kubectl get secret -n jenkins jenkins -o jsonpath='{.data.jenkins-admin-password}' | base64 -d
```

### Configure Jenkins Pipeline

1. **Create GitHub credentials:**
   - Go to: **Manage Jenkins** → **Credentials** → **System** → **Global credentials**
   - Click: **Add Credentials**
   - Type: **SSH Key**
   - ID: `github-ssh-key`
   - Add your GitHub SSH private key

2. **Create ECR Registry credentials:**
   - Click: **Add Credentials**
   - Type: **AWS**
   - ID: `ecr-registry-url`
   - Add your AWS credentials

3. **Create Pipeline Job:**
   - Click: **New Item**
   - Name: `django-app-pipeline`
   - Type: **Pipeline**
   - Definition: **Pipeline script from SCM**
   - SCM: **Git**
   - Repository URL: `https://github.com/your-username/django-app.git`
   - Branch: `*/main`
   - Script Path: `Jenkinsfile`
   - Save and **Build Now**

### Manual Pipeline Trigger

```bash
# Trigger the pipeline manually via Jenkins API
curl -X POST http://localhost:8080/job/django-app-pipeline/build \
  -u admin:password
```

### Monitor Build

```bash
# Watch Jenkins logs
kubectl logs -n jenkins -f deployment/jenkins-controller

# Check pipeline pod logs
kubectl logs -n jenkins -f pod/django-app-pipeline-xxx
```

## Viewing Results in Argo CD

### Access Argo CD

```bash
# Get Argo CD service endpoint
kubectl port-forward -n argocd svc/argo-cd-argocd-server 8443:443 &

# Open in browser: https://localhost:8443
```

### Argo CD Credentials

```bash
# Get admin password
kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

### Login to Argo CD

```bash
# Get Argo CD server address
ARGOCD_SERVER=$(kubectl get svc -n argocd argo-cd-argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')

# Login via CLI
argocd login ${ARGOCD_SERVER} \
  --username admin \
  --password "${ARGOCD_PASSWORD}" \
  --insecure
```

### Monitor Application Sync

```bash
# Watch application status
argocd app get django-app

# Follow real-time sync progress
argocd app wait django-app --sync

# List all applications
argocd app list
```

### View Application Logs

```bash
# Get deployed application logs
kubectl logs -n default -l app=django-app -f

# Check deployment status
kubectl get deployment,pods,services -n default
```

## CI/CD Workflow Example

1. **Push code to Django repository:**

   ```bash
   git push origin main
   ```

2. **Jenkins automatically:**
   - Detects the push (via webhook or polling)
   - Builds Docker image
   - Pushes to ECR
   - Updates Helm values with new image tag
   - Pushes back to Git

3. **Argo CD automatically:**
   - Detects Git changes
   - Syncs the application
   - Updates running deployment

4. **Verify deployment:**
   ```bash
   kubectl get pods -n default
   kubectl describe deployment django-app -n default
   ```

## Security Considerations

### Environment Variables

- Never commit `.env` or `terraform.tfvars` with sensitive data to Git
- Use AWS Secrets Manager or HashiCorp Vault for production
- Rotate credentials regularly

### RBAC Configuration

Jenkins and Argo CD pod service accounts have minimal required permissions configured in the Helm charts.

### Network Security

- EKS cluster uses private subnets for nodes
- Public access is controlled via security groups
- NAT gateways for outbound traffic

### Image Scanning

- ECR automatically scans images on push
- Configure **AWS Inspector** for continuous monitoring

## Cleanup & Cost Management

### Destroy Resources When Done

Unused AWS resources incur charges. Delete everything when your task is reviewed:

```bash
# Terminate Kubernetes resources first
kubectl delete all -n jenkins
kubectl delete all -n argocd
kubectl delete all -n default

# Destroy all infrastructure
terraform destroy

# Confirm the destruction
# Type "yes" when prompted
```

### Verification of Cleanup

```bash
# Check that resources are being deleted
terraform show

# Verify in AWS Console:
# - EC2 instances terminated
# - EKS cluster deleted
# - ECR repository empty/deleted
# - VPC and subnets removed
# - S3 bucket contents cleared (if using for state)
```

### State File Management

After `terraform destroy`:

```bash
# Back up the final state file
aws s3 cp s3://${STATE_BUCKET}/terraform.tfstate ./terraform.tfstate.backup

# Manually delete S3 bucket (if not needed)
aws s3 rm s3://${STATE_BUCKET} --recursive
aws s3api delete-bucket --bucket ${STATE_BUCKET}

# Delete DynamoDB table
aws dynamodb delete-table --table-name ${STATE_TABLE}
```
