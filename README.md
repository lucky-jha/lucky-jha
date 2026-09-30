# Hi, I'm Lucky Jha 👋

### Cloud & DevOps Engineer | AWS | Terraform | Docker | Kubernetes | CI/CD

I'm an engineering student focused on **Cloud Computing and DevOps Engineering**, with a strong hands-on approach to building, automating, containerizing, deploying, and managing cloud infrastructure.

I enjoy working close to the infrastructure layer — from **Linux servers and AWS networking** to **Infrastructure as Code, containers, Kubernetes, and CI/CD pipelines**.

My goal is to build reliable, automated, and scalable cloud environments while continuously improving my understanding through real hands-on projects.

---

## ☁️ About Me

- 🎯 Focused on **Cloud & DevOps Engineering**
- ☁️ Hands-on with **AWS Cloud Services**
- 🏗️ Building infrastructure using **Terraform (Infrastructure as Code)**
- 🐧 Comfortable working with **Linux and Bash scripting**
- 🐳 Containerizing and deploying applications with **Docker**
- ☸️ Working with **Kubernetes and Helm**
- 🔄 Building **CI/CD pipelines with GitHub Actions**
- 🐍 Using **Python and Boto3 for cloud automation**
- 📦 Working with Git and GitHub for version control and collaboration
- 📊 Exploring **cloud monitoring and observability with Amazon CloudWatch**
- 🚀 Learning by building and troubleshooting real infrastructure rather than only following tutorials

---

# 🛠️ Technical Skills

## ☁️ Cloud — AWS

Hands-on experience with core AWS services including:

- **Amazon EC2** — Compute, Linux servers, deployments
- **Amazon S3** — Object storage and static website hosting
- **Amazon VPC** — Virtual networks, subnets and networking
- **IAM** — Users, roles, policies and permissions
- **AWS Lambda** — Serverless computing
- **Amazon RDS** — Managed relational databases
- **Amazon DynamoDB** — NoSQL database
- **Amazon CloudWatch** — Monitoring, logs and observability
- **Amazon EKS** — Managed Kubernetes concepts and cloud-native infrastructure

---

## 🏗️ Infrastructure as Code

### Terraform

- AWS infrastructure provisioning
- VPC and networking infrastructure
- EC2 provisioning
- Security Groups
- Subnets and routing
- S3 infrastructure
- Infrastructure variables and outputs
- Terraform state
- Reusable infrastructure configuration
- Infrastructure lifecycle management

I use Terraform to move infrastructure from manual configuration toward **repeatable and version-controlled infrastructure**.

---

## 🐳 Containers & Docker

Hands-on experience with:

- Docker
- Dockerfiles
- Multi-stage Docker builds
- Docker images and containers
- Docker Hub
- Docker Compose
- Container networking
- Docker volumes
- Health checks
- Container restart policies
- Service dependencies
- Application + database containerization
- Building and deploying containers on AWS EC2

---

## ☸️ Kubernetes

Hands-on experience with Kubernetes fundamentals and workloads, including:

- Pods
- Namespaces
- Deployments
- ReplicaSets
- Services
- ConfigMaps
- Secrets
- Persistent Volumes
- Persistent Volume Claims
- StatefulSets
- DaemonSets
- Jobs
- CronJobs
- Horizontal Pod Autoscaling (HPA)
- Vertical Pod Autoscaling (VPA)
- Ingress
- RBAC
- Kubernetes networking concepts
- Helm
- Application deployment with Helm
- Kubernetes troubleshooting and debugging

---

## 🔄 CI/CD

### GitHub Actions

Hands-on experience building CI/CD workflows using **GitHub Actions**.

Experience includes:

- Workflow configuration using YAML
- Workflow triggers
- `push` and `pull_request` events
- Jobs and steps
- Environment variables
- GitHub Secrets
- Docker image builds
- Docker Hub authentication
- Docker image push/pull workflows
- Running containers as part of pipeline validation
- Application smoke testing
- Health checks
- Pipeline cleanup
- Automating application delivery through GitHub Actions

### CI/CD Pipeline Flow

```text
Developer
    │
    ▼
GitHub Repository
    │
    │ Push / Pull Request
    ▼
GitHub Actions
    │
    ├── Build
    ├── Test / Validate
    ├── Docker Build
    ├── Smoke Test
    └── Push Image
          │
          ▼
      Docker Hub
          │
          ▼
     Deployment
