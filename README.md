# terraform_ec2_provision
This Terraform script provisions an EC2 instance on AWS with the following:  -Key Pair for SSH access (terra-key-ec2)  - Uses Default VPC  -Security Group allowing SSH (port 22) and all outbound traffic  - EC2 Instaallence with:  Custom AMI, instance type, and root volume Nginx auto-instd via install_nginx.sh (user data)
