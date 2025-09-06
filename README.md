# AWS Secure VPC Architecture (Terraform)

This project provisions a secure AWS VPC using Terraform, with:

- VPC with Public & Private Subnets  
- Internet Gateway + NAT Gateway  
- Bastion Host in Public Subnet (for SSH access)  
- Private EC2 Instance (no public IP)  
- IAM Role + Instance Profile for secure S3 access  

# 🚀 Skills Demonstrated
- AWS Networking (VPC, Subnets, Route Tables, NAT, IGW)  
- Security (Security Groups, Bastion Host)  
- IAM Roles (best practices for EC2 access)  
- Infrastructure as Code with Terraform  

# 📂 Project Structure
provider.tf # AWS provider config
variables.tf # Input variables
main.tf # VPC, Subnets, NAT, Bastion, Private EC2, IAM Role
outputs.tf # Outputs (Bastion IP, Private EC2 IP/ID)


# 🔧 Deployment
```bash
terraform init
terraform plan -var="key_name=mykey"
terraform apply -var="key_name=mykey" -auto-approve


# 🔧 Deployment
```bash
terraform init
terraform plan -var="key_name=mykey"
terraform apply -var="key_name=mykey" -auto-approve

terraform destroy -var="key_name=mykey" -auto-approve

