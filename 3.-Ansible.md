## Ansible Playbook
The playbook can be found [here](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/ansible/main.yaml)

## Setup Environment
The playbook sets up the environment by installing necessary software and preparing directories on target hosts.
### Pre-tasks:
* Update the package manager cache:
* Updates the APT package manager cache to ensure the latest package data is used during installation. Cache is valid for 1 hour.

### Tasks
1. Install Docker (using a role):
  * The bsmeding.docker role is included to automate the installation of Docker on the target machine.
    This role is installed earlier during instance setup with a user script in the compute [module](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/modules/compute/instance.tf)
```
resource "aws_instance" "ansible_controller" {
  instance_type = "t2.micro"
  ami = data.aws_ami.ubuntu.id
  subnet_id = var.subnet_id[0]
  vpc_security_group_ids = [var.ansible_controller-sg]
  key_name = var.private_key.id
  
  # User script to install ansible along with directory creation
  user_data = <<-EOT
    #!/bin/bash
    set -e 
    sudo apt update -y
    sudo apt install -y software-properties-common
    sudo add-apt-repository --yes --update ppa:ansible/ansible
    sudo apt install -y ansible
    sudo mkdir -p /etc/ansible/roles /home/ubuntu/ansible/dependencies
    sudo chown -R ubuntu:ubuntu /home/ubuntu/ansible
    sudo ansible-galaxy install --roles-path=/etc/ansible/roles/ bsmeding.docker
  EOT

  tags = {
    Name = "ansible-controller"
  }
}
```

2. Ensure /app directory exists:
  * Ensures that the `/app` directory exists with the correct permissions (0755), owned by root.

3. Copy Dependencies to /app:
  * Copies the entire contents of the `dependencies` directory from the Ansible controller to the `/app` directory on the target machine, ensuring correct ownership and permissions (0755).

4. Move docker-compose.yml to Parent Directory:
  * Moves the `docker-compose.yaml` file from the dependencies directory to the `/app` directory’s parent directory. The creates condition ensures this action runs only if the file doesn't already exist at the target location.

5. Install Certbot and Dependencies:
  * Installs the necessary packages to enable Certbot for SSL certificate management, including certbot, software-properties-common, and the python3-certbot-dns-route53 plugin for DNS validation with Route 53.

6. Obtain SSL Certificate Using Certbot:
  * Runs Certbot to obtain an SSL certificate for the domain and its wildcard subdomains, using DNS validation through Route 53. The certificate is saved in `/etc/letsencrypt/live/` for the specified domain.


  **NOTE:** A suitable EC2 role must be attached to the instance with the necessary permissions to interact with Route 53 for DNS validation. You can find the required policy for DNS validation in the AWS documentation or in the policy file located in the repository under the [Route53 module](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/modules/route53/policy.tf). 
```
resource "aws_iam_policy" "route53_policy" {
  name        = "route53-policy"
  description = "Policy for EC2 to interact with Route 53"
  policy      = jsonencode({
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "route53:ListHostedZones",
                "route53:GetChange"
            ],
            "Resource": [
                "*"
            ]
        },
        {
            "Effect" : "Allow",
            "Action" : [
                "route53:ChangeResourceRecordSets"
            ],
            "Resource" : [
                "${data.aws_route53_zone.selected_zone.arn}"
            ]
        }
    ]
})
}
```
This policy allows Certbot to create and update DNS records for domain validation.


7. Start Docker Compose:
  * Starts the Docker Compose application in detached mode (-d) from the `/app` directory. The changed_when: false ensures this task is not flagged as "changed" unless the state of the container actually changes.