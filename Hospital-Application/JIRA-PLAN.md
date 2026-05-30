# Jira Planning: EKS Migration of Hospital Application

## Epic: EKS Migration & DevOps Modernization
**Description:** Modernize the deployment architecture for the Hospital Application by migrating to an AWS EKS (Kubernetes) cluster. This initiative includes source code governance, Dockerization, infrastructure provisioning, K8s deployments, Helm packaging, and a fully automated CI/CD pipeline.

### Story 1: Source Code Governance
**Description:** Establish project structure, branching strategy, and Pull Request workflow.
- **Subtask 1.1:** Clone existing repository and structure directories (kubernetes, helm, docker).
- **Subtask 1.2:** Implement PR policies (prevent direct commits to main).

### Story 2: Application Containerization
**Description:** Create Dockerfiles and package the application into a container image.
- **Subtask 2.1:** Write production-ready Dockerfile for the Node.js application.
- **Subtask 2.2:** Test Docker image locally.

### Story 3: Image Registry Configuration
**Description:** Set up Docker Hub integration and push the application image.
- **Subtask 3.1:** Create Docker Hub repository.
- **Subtask 3.2:** Tag and push v1.0.0 image.

### Story 4: Provision Production EKS & Bastion Host
**Description:** Build out the AWS infrastructure using eksctl.
- **Subtask 4.1:** Provision EKS cluster in ap-south-2 with private worker nodes.
- **Subtask 4.2:** Provision EC2 Bastion Host in a public subnet for cluster management.

### Story 5: Kubernetes Manifests & Persistent Storage
**Description:** Create Kubernetes resource files for the application and MongoDB.
- **Subtask 5.1:** Create MongoDB StatefulSet/Deployment and PVC for persistent data.
- **Subtask 5.2:** Create Node.js App Deployment, LoadBalancer Service, and ConfigMaps/Secrets.

### Story 6: Helmification
**Description:** Convert static Kubernetes YAML files into a dynamic Helm chart.
- **Subtask 6.1:** Scaffold Helm chart structure.
- **Subtask 6.2:** Parameterize values (replicas, image tags) into `values.yaml`.

### Story 7: CI/CD Release Workflow
**Description:** Automate the build and deployment process via GitHub Actions.
- **Subtask 7.1:** Configure GitHub secrets (Docker credentials, AWS credentials, Kubeconfig).
- **Subtask 7.2:** Write `.github/workflows/deploy.yml` pipeline.
