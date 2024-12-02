# Repository Structure
This project follows a modular and organized approach to infrastructure provisioning and application deployment.
```
├── README.md              
├── ansible                  # Contains the main Ansible playbook for setting up the environment.
│   └── main.yaml            
├── dependencies             # Directory containing configuration files and scripts.
│   ├── env                  # Environment-specific variables or configurations
│   ├── grafana              # Grafana-related configuration and dashboards.
│   │   ├── dashboards       
│   │   ├── datasource.yaml  
│   │   └── default.yaml     
│   ├── nginx                # Nginx configuration files.
│   │ 
│   └── scripts              # Configuration files for Prometheus, Loki, and other services.
│       ├── blackbox.yml    
│       ├── loki-config.yaml 
│       ├── prometheus.yaml  
│       └── promtail-config.yaml
├── dev                      # Terraform configuration for the development environment.
│   ├── backend.tf           # Configuration for the backend storage of Terraform state.
│   ├── main.tf              
│   ├── outputs.tf           
│   ├── providers.tf        
│   └── vars.tf              
├── modules                  # Terraform modules to provision various infrastructure components.
│   ├── ansible              # Module to provision Ansible-related resources.
│   │   ├── main.tf         
│   │   └── vars.tf         
│   ├── compute              # Module for provisioning EC2 instances.
│   │   ├── instance.tf      # EC2 instance configuration.
│   │   ├── output.tf        
│   │   └── vars.tf          
│   ├── network              # Module for provisioning networking components (e.g., VPC, security groups).
│   │   ├── outputs.tf       
│   │   ├── sg.tf            # Security group configurations.
│   │   ├── vars.tf          
│   │   └── vpc.tf           # VPC configuration.
│   ├── playbook             # Module for provisioning playbook-related resources.
│   │   ├── main.tf         
│   │   └── vars.tf          
│   ├── route53              # Module for managing Route 53 DNS configurations.
│   │   ├── main.tf          # Terraform configuration for Route 53.
│   │   ├── outputs.tf      
│   │   ├── policy.tf        # IAM policy for Route 53 management.
│   │   └── vars.tf          
│   ├── sshkey               # Module for managing SSH keys.
│   │   ├── main.tf          # Terraform configuration for SSH key management.
│   │   └── outputs.tf     
│   └── template             # Template for provisioning various infrastructure components.
│       ├── main.tf          
│       └── vars.tf          
├── templates                # Directory containing Terraform and Ansible configuration templates.
    ├── backend-env.tpl      
    ├── docker-compose.tpl   
    ├── frontend-env.tpl     
    ├── grafana.ini.tpl      
    ├── inventory.tpl        
    └── nginx.conf.tpl       
```

When you run `terraform apply`, Terraform provisions the necessary infrastructure and resources as defined in the configuration files. As part of this process, it also populates specific directories with configuration templates to ensure that everything is set up correctly.


`Note:` The domain variables are crucial in configuring the infrastructure and services correctly. 
* Domain Variable: During terraform apply, Terraform processes the domain variables (e.g., `${domain_name}`), and the values are injected into the templates.
example:
```
# Redirect HTTP to HTTPS for the main domain
server {
    listen 80;
    server_name ${domain} www.${domain};  # The domain variable is replaced here
    return 301 https://$host$request_uri;
}
```
When the template is populated, ${domain} gets replaced with the actual domain name provided through the input variables (e.g., example.com).


This same approach is applied across various templates (such as Docker Compose, Grafana, etc.) to configure services with the appropriate domain-specific settings during the provisioning process.

### Directory Population
* Nginx Directory: The Nginx configuration files [nginx.conf.tpl](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/nginx.conf.tpl) are populated here from the corresponding template, ensuring the correct setup of Nginx for your application.

* Ansible Directory: The Ansible playbook directory [inventory.ini](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/inventory.tpl) file gets populated with the IP addresses of the provisioned instances, along with necessary SSH details. This allows Ansible to communicate with the correct machines when executing playbooks.
  ```
  [web]
  ${join("\n", [for ip in split(",", private_ips) : "${ip} ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/ansible.pem"])}
  ```
  This project is designed to scale based on the number of instances provisioned. The private IPs of the instances are populated in the Ansible inventory file, allowing Ansible to communicate over the **private network.** The security group is configured to only allow SSH access from a specific instance, which acts as a bastion jump host. All other inbound SSH connections are blocked, ensuring that communication happens securely through the jump host. This setup prevents direct SSH access to other instances, adding an additional layer of security.

* Dependencies Directory:

  * Env: This directory is populated with environment-specific configurations, which may include environment variables or service configurations specific to your deployment. i.e the [frontend env](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/frontend-env.tpl) and [backend env](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/backend-env.tpl) which is required for the application on deployment

  * Grafana: The Grafana configurations `.ini` [file](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/grafana.ini.tpl) is populated here. This allows you to further configure any other specific configurations required for the grafana application 

  * Docker Compose: The [docker-compose.tpl](https://github.com/Darkk-kami/terraform-ansible-docker/blob/main/templates/docker-compose.tpl) template is populated into the dependencies directory with the necessary environment variables, allowing Docker to manage and scale containers based on the configuration.

***

# Terraform Modules
This [directory](https://github.com/Darkk-kami/terraform-ansible-docker/tree/main/modules) contains the Terraform modules required to provision the necessary infrastructure for your deployment. When you run `terraform apply` in the working directory at `./dev/` , the following modules will be executed, each with specific inputs and configurations.
## Network
```
module "network" {
  source = "../modules/network"
  dns_hostnames = "true"
  public_subnets_no = 3
  desired_azs = 100
  map_public_ip = true
  inbound_ports = [ 80, 443 ]
  tags = {
    env = "dev"
  }
}
```
**Inputs:**
* `dns_hostnames = true:` Enables DNS hostnames for instances
* `public_subnets_no = 3:` Specifies the number of public subnets to be created.
* `desired_azs = 100:` Specifies the desired number of availability zones for high availability.


  **n.b**: if you noticed the desired az is set at `100`. Cloud regions have a limited number of AZs available, and sometimes the requested AZs exceed the available ones. To handle this, our Terraform configuration dynamically adjusts to the available AZs in the region and ensures subnets are created without exceeding the available resources.
  ```
  locals {
  effective_azs = min(var.desired_azs, length(data.aws_availability_zones.available_azs.names)) 
  az_list       = slice(data.aws_availability_zones.available_azs.names, 0, local.effective_azs)
  }

  resource "aws_subnet" "public_subnets" {
    count                   = var.public_subnets_no
    vpc_id                  = aws_vpc.vpc.id
    cidr_block              = cidrsubnet(var.cidr_block, 8, count.index) 
    availability_zone       = local.az_list[count.index % length(local.az_list)] 
    map_public_ip_on_launch = var.map_public_ip
    tags                    = var.tags
  }
  ```

  * `effective_azs:` This local variable ensures that the number of AZs used does not exceed the actual available AZs in the region. It compares the requested desired_azs (the number of AZs specified by the user) with the actual number of AZs available (length(data.aws_availability_zones.available_azs.names)). The result is the minimum of these two values, ensuring that we do not try to use more AZs than are available.

  * `az_list:` Once the effective number of AZs is determined, this variable slices the list of available AZs to match the effective_azs. For example, if only 3 AZs are available but 5 are requested, it will only use the 3 available AZs.

  Subnet Creation:
    * aws_subnet resource: For each public subnet, the count argument is used to create the required number of subnets. The cidr_block is dynamically calculated using the cidrsubnet function to allocate a unique subnet IP range for each subnet.

    * availability_zone: The key part of this logic is the round-robin distribution of subnets across the available AZs. The AZ is chosen using the modulo operator (%), which ensures that subnets are distributed evenly across the available AZs. If the number of subnets exceeds the number of AZs, it wraps around and reassigns AZs starting from the first one.



* `map_public_ip = true:` Ensures public IP addresses are assigned to instances in public subnets.
* `inbound_ports = [80, 443]:` Allows HTTP (80) and HTTPS (443) inbound traffic.


## SSH Key
```
module "sshkey" {
  source = "../modules/sshkey"
}
```
This module generates an SSH key pair dynamically and uses it to create an EC2 key pair for secure access.

* `tls_private_key:` Generates a new RSA private key.
* `aws_key_pair:` Uses the generated public key to create an EC2 key pair.
* `local_file:` Stores the private key in the dev directory as a .pem file for SSH access to the Ansible controller.
This approach ensures that SSH keys are dynamically generated, adding security by regularly rotating keys.


## Compute
```
module "compute" {
  source = "../modules/compute"
  distro_version = "22.04"
  security_group_id = module.network.security_group_id
  subnet_id = module.network.subnet_ids
  ansible_controller-sg = module.network.ansible_sg_id
  instance_profile = module.route53.ec2_instance_profile
  instance_type = "t2.medium"
  private_key = module.sshkey.private_key
  tls_key = module.sshkey.tls_key

}
```
This module provisions EC2 instances and uses the dynamically generated SSH key to enable secure communication.
* `distro_version`: Specifies the desired distribution version for the EC2 instance (e.g., Ubuntu 22.04).
* `security_group_id`: Associates the EC2 instance with the security group defined in the `network module` to control inbound and outbound traffic.
* `subnet_id`: Specifies the subnet ID from the `network module`, determining where the instance will be deployed.
* `ansible_controller-sg`: Specifies the security group ID for the Ansible controller, enabling SSH access from the controller to other instances.
* `instance_profile`: This uses an iam role created in the route53 module, allowing the instance to assume the role for certbot to interact with route53
* `instance_type`: Defines the EC2 instance type for the worker node (e.g., t2.medium).
  **note:** the ansible controller is hardcoded at a t2.micro
* `private_key`: It provisions the EC2 instances (including the Ansible controller) using the previously provisioned SSH key
* `tls_key`:
  * `copy_ssh_key`: The SSH key is copied to the Ansible controller instance, where it is stored as /home/ubuntu/.ssh/ansible.pem and the appropriate permissions are set. This allows the controller to connect securely to the other instances over the private network.
    ```
    # Copy SSH key to Ansible controller and set permissions
    resource "null_resource" "copy_ssh_key" {
      provisioner "file" {
        content     = var.tls_key
        destination = "/home/ubuntu/.ssh/ansible.pem"

        connection {
          type        = "ssh"
          host        = aws_instance.ansible_controller.public_ip
          user        = "ubuntu"
          private_key = var.tls_key
        }
      }

      provisioner "remote-exec" {
        inline = [
          "chmod 400 /home/ubuntu/.ssh/ansible.pem"
        ]

        connection {
          type        = "ssh"
          host        = aws_instance.ansible_controller.public_ip
          user        = "ubuntu"
          private_key = var.tls_key
        }
      }

      depends_on = [ aws_instance.ansible_controller ]
    }
    ```
  This approach ensures a dynamic and secure method for connecting instances, leveraging the generated SSH key for seamless access management.

## Route 53
```
module "route53" {
  source = "../modules/route53"
  domain = var.domain
  app_instance = module.compute.app_instance
}
```
* `domain:` The domain name for which DNS settings will be configured.
* `app_instance:` The EC2 instance created in the compute module are associated with DNS records here. This ensures that the instances are accessible via the domain name.
* This module creates two DNS records for the specified domain:
  * A Record: Maps the domain (e.g., example.com) to the public IP of the first application instance.
  * Wildcard Record: Maps all subdomains (e.g., *.example.com) to the same public IP.
* This module also creates the required role and policy which is attached to the ec2 instance as explained earlier

## Template
```
module "templates" {
  source = "../modules/template"
  domain = var.domain
}
```
As explained in the [ansible](https://github.com/Darkk-kami/terraform-ansible-docker/wiki/3.-Ansible) section, this module is responsible for populating various configuration files based on the provided domain. It takes the domain variable and generates the necessary templates for services like Nginx, Grafana, and others. The module ensures that the configurations are customized for the specific domain before being used in the deployment.

## Ansible
The Ansible module is responsible for provisioning and configuring the Ansible controller. It does the following:
* Render Inventory Template: The ansible_inventory template is rendered with the private IPs of the instances, which are passed as variables.
* Write Inventory File: The rendered inventory file is saved to the Ansible directory, which allows Ansible to target the instances for configuration.
* Copy Ansible Configurations: Copies the Ansible configuration files to the Ansible controller, ensuring that it has all the necessary files to manage the infrastructure.
* Copy Application Dependencies: Copies any application-specific dependencies or configuration files to the Ansible controller, enabling it to manage the application environment.

## Trigger Playbook
The trigger_playbook module is responsible for triggering the Ansible playbook execution after the infrastructure has been provisioned
* Source Configuration: The module references the playbook directory, where the Ansible playbook is located.
* Inputs:
    * `domain` and `email` are passed to the playbook to ensure the domain and email-related configurations are included.
* `tls_key` is passed to authenticate the Ansible controller using the dynamically generated SSH key.
* `ansible_controller` is the target instance to run the playbook on.


* Dependencies: It depends on the completion of the ansible and route53 modules, ensuring the necessary configurations (e.g., Ansible setup, DNS records) are in place before the playbook is executed.
```
# Trigger ansible playbook
resource "null_resource" "ansible_play" {
  provisioner "remote-exec" {
    inline = [
      "sleep 90",
      ". ~/.bashrc",
      "which ansible-playbook",
      "ansible-playbook --version",
      "ls -la ~/ansible/",
      "cd ~/ansible/",
      "export ANSIBLE_HOST_KEY_CHECKING=False",
      "ansible-playbook -i inventory.ini main.yaml --extra-vars 'domain_name=${var.domain} email=${var.email}'"
    ]
```
* Commands Executed:

  * `sleep 90:` Pauses for 90 seconds to allow the system to stabilize before running the playbook.
  * `. ~/.bashrc:` Ensures the user's environment is set up correctly.
  * `which ansible-playbook` and `ansible-playbook --version`: Verifies that Ansible is installed and accessible.
  * ``ls -la ~/ansible/`: Lists the files in the Ansible directory to confirm it's correctly copied.
  * `cd ~/ansible/`: Changes the directory to the Ansible folder.
  * `export ANSIBLE_HOST_KEY_CHECKING=False`: Disables SSH host key checking for Ansible to prevent issues with unknown hosts.
  * `ansible-playbook -i inventory.ini main.yaml --extra-vars 'domain_name=${var.domain} email=${var.email}'`: Executes the Ansible playbook, passing the domain and email as extra variables.

This module ensures that once the infrastructure is provisioned and configured, the Ansible playbook is automatically triggered to manage or deploy the application.