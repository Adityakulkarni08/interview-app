Cloud-Native HTTP Application & CI/CD Pipeline
This project demonstrates a production-grade deployment of a containerized Node.js application on Google Cloud Platform (GCP). The architecture includes security, automated environment seperation, and private networking within a custom VPC.

Architecture Overview
The system is built using a serverless approach combined with networking isolation.
Compute: Google Cloud Run (Serverless) for high availability and auto-scaling.
Networking: Custom VPC with Direct VPC Egress, ensuring all outbound traffic from the application is routed through a private subnet (10.0.1.0/24).
Security: Keyless authentication via Workload Identity Federation (WIF), eliminating the need for long-lived service account keys.
CI/CD: GitHub Actions orchestrating the Build-Push-Deploy lifecycle.
Load Balancing: Global HTTPS Load Balancing provided by the Cloud Run ingress layer.


CI/CD Pipeline & Environments
The pipeline is designed to support a multi-environment strategy (Development & Production) from a single source.
Branch        Env            GCP Service Name    NODE_ENV
main        production     interview-app-prod   production
develop       dev          interview-app-dev    development

Pipeline Workflow
OIDC Authentication: GitHub exchanges a short-lived token with GCP via Workload Identity Federation.
Containerization: The app is built using a minimal node:18-alpine base image.
Artifact Registry: Images are tagged with both the branch name and the unique git-sha for full traceability.
Automated Deployment: Deployments target specific VPC subnets and apply environment-specific configurations.


Security Best Practices
Least Privilege: The deployment service account is restricted to specific IAM roles (Artifact Registry Writer, Cloud Run Developer).
Network Isolation: By using a custom VPC instead of the 'Default' network, maintaining control over internal traffic flow and firewall rules.
Keyless Auth: utilized OIDC (OpenID Connect) to authenticate GitHub Actions, removing the risk associated with static .json credentials.
Minimal Image: The Dockerfile is optimized to include only the necessary production dependencies, reducing potential CVE exposure.
The application is configured for SSL termination at the Global Load Balancer level. While the internal container listens on standard HTTP (port 8080), all public-facing traffic is served over HTTPS to ensure encryption in transit.
I included the IAM binding in the pipeline to ensure the deployment is fully automated and reproducible. If we decided to spin up a third environment (like staging or feature-x), the pipeline would handle the networking and the public access automatically without requiring manual intervention in the GCP Console.

Tech Stack
Language: Node.js 
Cloud: Google Cloud Platform (GCP)
CI/CD: GitHub Actions
Containerization: Docker
Infrastructure: gcloud CLI / VPC-native Networking

Deliverables
GitHub Repository: https://github.com/Adityakulkarni08/interview-app.git
URL and Health Check: 
https://interview-app-prod-165467556081.us-central1.run.app
https://interview-app-prod-165467556081.us-central1.run.app/health


Assumptions & Trade-offs
I selected Google Cloud Run for this deployment over GKE or Compute Engine for the following reasons:
Cost-Optimization: Unlike GKE or GCE, which require provisioned resources that run 24/7, Cloud Run offers a "pay-as-you-go" model that is ideal for this specific workload.
Operational Efficiency: Cloud Run is a managed serverless platform that handles scaling and infrastructure maintenance automatically, allowing the focus to remain on the application logic.
Built-in Networking: Cloud Run provides native HTTPS Load Balancing and SSL termination.

Assumption: Given the scope of the interview, a single GCP project was used.

Environment Isolation: For this project, Dev and Prod are managed within a single GCP project using naming conventions and VPC subnets. In a full-scale production environment, I would use separate GCP Projects to ensure complete administrative and security checks.
