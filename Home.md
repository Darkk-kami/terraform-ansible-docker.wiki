# Project Overview
This project is a modern, automated solution for provisioning cloud infrastructure and configuring application environments. It combines Terraform and Ansible to simplify and standardize the deployment process, focusing on reliability, scalability, and maintainability.

The project is structured to showcase best practices in Infrastructure as Code (IaC) and Configuration Management

## Terraform
Terraform handles the provisioning of cloud resources. By defining infrastructure in code, it ensures reproducibility and version control for cloud environments. Examples of resources provisioned in this project include:

* Compute Instances (e.g., AWS EC2) for hosting application and monitoring stacks.
* Networking Resources like VPCs, subnets, and security groups for secure and isolated infrastructure.
* DNS Management to propagate domain names with dynamically assigned IP addresses.


## Ansible
Ansible takes over where Terraform ends, handling configuration management and software deployment on the provisioned infrastructure. It:
* Installs and configures dependencies (e.g., Docker, Docker Compose).
* Deploys application components (React frontend, FastAPI backend, PostgreSQL database).
* Sets up a robust monitoring stack (Prometheus, Grafana, Loki, and Promtail).
* Ensures idempotency, meaning tasks run consistently without redundant operations.

## Features
### Infrastructure as Code (IaC)
Terraform's declarative syntax defines the entire infrastructure. Key highlights include:

* Automated provisioning of compute resources with predefined instance types and storage configurations.
* Networking setup with private/public subnets, NAT gateways, and security groups.
* Seamless integration with AWS Route 53 for automatic DNS propagation, ensuring the application remains accessible after each deployment.

### Configuration Management
Using Ansible, the project ensures a smooth deployment pipeline:

* Application directories and required dependencies are copied to the target hosts.
* Containers are managed via Docker Compose, ensuring portability and ease of scaling.
* Custom dashboards are provisioned by copying JSON configuration files into monitoring tools.

### Automatic DNS Management
DNS propagation is seamlessly integrated into the deployment process. Each time Terraform provisions a new instance:

* It assigns an IP address to the host.
* Automatically updates the DNS records via AWS Route 53.
* Ensures zero downtime by mapping the domain name to the new IP.

### Monitoring and Observability
The monitoring stack includes:

* Prometheus: Captures metrics from the application and infrastructure.
* Grafana: Provides visualization with preconfigured dashboards.
* Loki and Promtail: For centralized logging, ensuring easy debugging.
* cAdvisor: Tracks container performance.

## Architecture Workflow: Infrastructure
![infra](https://github.com/user-attachments/assets/93eea08c-481c-4dba-9cc1-80125d9aee52)

The infrastructure consists of a simplified yet robust setup designed for clarity and ease of understanding.


Key Components:
* Two Subnets: A private network for secure communication.
* Two Instances:
  * Ansible Controller: Manages configuration tasks and communicates with nodes.
  * Node: Hosts the application and monitoring stacks.
  * Private Networking: All communication between the Ansible controller and the nodes occurs over the private network, ensuring security by isolating this communication from the public internet.

This architecture is scalable and can accommodate more advanced configurations, such as:
* Additional subnets for further isolation.
* Deployment across multiple Availability Zones (AZs).
* Increasing the number of instances for redundancy or scaling needs.

## Architecture workflow: Application
![app](https://github.com/user-attachments/assets/888dfe85-3da8-4d92-8eb9-5302a9c9d984)

### Application components Overview:

* Frontend (React):
  * The React app is the user-facing component that users will interact with.
  * It communicates with the FastAPI backend via HTTP requests, usually through an API.
  * In this setup, React is served through Nginx.

* Backend (FastAPI):
  * FastAPI serves as the backend of the application, handling business logic and API requests.
  * The backend will connect to a PostgreSQL database for data storage.

* Database (PostgreSQL):
  * PostgreSQL is the relational database used to store the application's data.
  * It will be deployed directly inside a Docker container.

* Reverse Proxy (Nginx):
  * Nginx serves as the reverse proxy between the React frontend and the FastAPI backend.
  * It ensures the frontend requests are routed to the correct backend services, and handles SSL termination.

### Monitoring Stack:
* Prometheus: Collects metrics from the application.
* Grafana: Visualizes those metrics in the form of dashboards.
* Loki & Promtail: Handle logging to gather and aggregate logs from the application for monitoring and debugging purposes.



***

The [Ansible](https://github.com/Darkk-kami/terraform-ansible-docker/wiki/Ansible) and [Deployment](https://github.com/Darkk-kami/terraform-ansible-docker/wiki/Deployment-Process) section provides a more concise and detailed provison of the infrastructure
