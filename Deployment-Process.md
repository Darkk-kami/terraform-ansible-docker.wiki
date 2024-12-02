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

