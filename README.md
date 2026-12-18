# AWS Terraform Modules

This repository has reusable modules for AWS Infrastructure with examples.

## ECR

Docker images are stored in AWS ECR.

```hcl
module "ecr" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//ecr"

  name    = "my-ecr-repo"
  service = "auth"
  env     = "dev"
}
```

## VPC

Isolated virtual network in AWS where your compute resources live.

```hcl
module "vpc" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//vpc"

  vpc_name                  = "My VPC"
  project_name              = "Project"
  vpc_cidr                  = "10.0.0.0/16"
  public_subnets            = local.public_subnets
  private_subnets           = local.private_subnets
  internet_gateway_name     = "My Internet Gateway"
  public_rt_destination_ip  = "0.0.0.0/0"
  public_rt_name            = "My Public Route Table"
  nat_eip_name              = "My NAT EIP"
  nat_gateway_name          = "My NAT GW"
  private_rt_destination_ip = "0.0.0.0/0"
  private_rt_name           = "My Private Route Table"
}
```

If using Kubernetes, provide tags so the AWS Load Balancer Controller can discover the which subnets to use when creating AWS load balancers.

```hcl
module "vpc" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//vpc"

  # Existing configuration...
  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
  }
}
```

Note: above not required for ECS as ALB is provision via Terraform and subnets configured there.

```hcl
locals {
  public_subnets = {
    az1 = {
      cidr = "10.0.0.0/24"
      az   = "eu-west-2a"
    }
    az2 = {
      cidr = "10.0.1.0/24"
      az   = "eu-west-2b"
    }
  }

  private_subnets = {
    az1 = {
      cidr = "10.0.2.0/24"
      az   = "eu-west-2a"
    }
    az2 = {
      cidr = "10.0.3.0/24"
      az   = "eu-west-2b"
    }
  }
}
```

### CIDR block

Defines a range of IP addresses your network can support for your resources. Everything inside your VPC - like EC2, ECS, RDS gets an IP from this range.

### Subnets

Section of VPC which organises public and private services. Public subnets can be reached from outside like load balancers. Private subnets can’t be accessed from outside the network e.g. ECS.

### Internet Gateway

Internet Gateway allows inbound & outbound traffic between VPC and the internet for resources in subnets that are routed and allowed by security groups.

### NAT Gateway

Allows resources in a private subnet to access the internet.

### Route tables

Used to direct traffic flow.

## S3

AWS S3 provides cloud storage.

```hcl
module "s3" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//s3"

  bucket      = "state-bucket-123"
  bucket_name = "Terraform State Bucket"
}
```

## SSM

AWS Systems Manager > Parameter Store is used to store non-sensitive values.

```hcl
module "ssm" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//ssm"

  ssm_parameters = local.ssm_parameters
}
```

```hcl
locals {
  ssm_parameters = {
    "/service/postgres_user" : "pg_user"
  }
}
```

Access and use values by:

```hcl
data "aws_ssm_parameter" "postgres_user" {
  name = "/locked-out/postgres_user"
}
```

```hcl
value = data.aws_ssm_parameter.postgres_user.value
```

## ASM

Amazon Secrets Manager used to store sensitive values.

```hcl
module "asm" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//asm"

  secrets = local.secrets
}
```

```hcl
locals {
  secrets = jsondecode(file("secrets.json"))
}
```

```json
{
  "MY_SECRET": "secret-value"
}
```

Access and use values by:

```hcl
data "aws_secretsmanager_secret" "postgres_secret" {
  name = "MY_SECRET"
}

data "aws_secretsmanager_secret_version" "postgres_secret_value" {
  secret_id = data.aws_secretsmanager_secret.postgres_secret.id
}
```

```hcl
value = data.aws_secretsmanager_secret.postgres_secret.arn
  
value = data.aws_secretsmanager_secret_version.postgres_secret_value.secret_string
```

## CloudWatch

```hcl
module "auth_cloudwatch" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//cloudwatch"

  cluster_name       = "cluster-name"
  service            = "auth"
  log_retention_days = 5
  env                = "dev"
}
```

## EKS

```hcl
module "eks" {
  source = "git::https://github.com/AbulSyed/aws-terraform-modules.git//eks"

  project_name = "Project"
}
```
