This section focuses on the necessary prerequisites that must be met.

##  AWS CLI Setup
The AWS CLI is essential for managing cloud resources programmatically. Here's a step-by-step guide on setting it up and configuring it for this project.
* Download and install the aws CLI for your [platform](https://aws.amazon.com/cli/)
* configure the cli with your user `aws configure` and follow the prompts

You can otherwise export the credentials as environment variables or in the providers block.
```
export AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_DEFAULT_REGION="your-region"
```
```
provider "aws" {
  access_key = "your-access-key-id"
  secret_key = "your-secret-access-key"
  region     = "your-region"
}
```

Below is the heirarichal order Terraform uses for access.
1. Explicit credentials in the Terraform provider block.
2. Environment variables (**AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_DEFAULT_REGION**).
3. AWS credentials file (~/.aws/credentials).
4. AWS profile specified by **AWS_PROFILE.**
5. IAM role for EC2 (if running on an AWS instance).
6. Default credential chain.

The IAM user must have the following permissions:


Compute (EC2):
* `ec2:DescribeInstances`
* `ec2:CreateInstances`
* `ec2:TerminateInstances`
* `ec2:AllocateAddress`
* `ec2:AssociateAddress`
* `ec2:CreateSecurityGroup`
* `ec2:AuthorizeSecurityGroupIngress`

Networking (VPC):
* `ec2:CreateVpc`
* `ec2:DescribeVpcs`
* `ec2:CreateSubnet`
* `ec2:DescribeSubnets`


DNS (Route 53):
* `route53:ChangeResourceRecordSets`
* `route53:ListHostedZones`

IAM:
* `iam:PassRole`

This project is configured with a remote S3 backend. However, you can uncomment the backend block if needed, but it is good practice to always use a remote backend.
```
terraform {
  backend "s3" {
    bucket = "your-terraform-state-bucket"
    key    = "path/to/terraform.tfstate"
    region = "us-east-1"
  }
}
```
If you choose to use a remote S3 backend, you must have the following permissions:


S3:
* `s3:CreateBucket (if the bucket does not exist)`
* `s3:PutObject`
* `s3:GetObject`
* `s3:ListBucket`
* `s3:DeleteObject`

## Route53 Hosted Zone
"Next, ensure you have a Route 53 hosted zone. The hosted zone name must match your domain name exactly. This is crucial for proper DNS configuration and routing. If the domain name and hosted zone name do not match, DNS resolution will **fail.**





