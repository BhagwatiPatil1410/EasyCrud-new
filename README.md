EasyCRUD – CI/CD on AWS EKS with Jenkins

A full-stack CRUD application (React/Vite frontend + Spring Boot backend + MySQL) containerized with Docker, built and delivered through a Jenkins pipeline, and deployed to Amazon EKS with Amazon RDS (MySQL) as the database.

Show Image Show Image Show Image Show Image Show Image

Table of Contents
Architecture
Tech Stack
Screenshots
Project Structure
Prerequisites
Setup Guide
1. Install Jenkins
2. Install Docker
3. Install AWS CLI, kubectl and eksctl
4. Create the EKS Cluster
5. Configure RDS and Network Connectivity
6. Build and Push Docker Images
7. Deploy to Kubernetes
CI/CD Pipeline
Configuration
Verification
Troubleshooting
Cleanup
Security Notes
Author
Architecture
Developer ──push──▶ GitHub ──webhook──▶ Jenkins (EC2)
                                           │
                          build & push     ▼
                                      Docker Hub
                                           │
                                  kubectl apply / rollout
                                           ▼
        ┌──────────────────── Amazon EKS (ap-northeast-1) ───────────────────┐
        │   Frontend Pod (Nginx :80)  ──▶  Backend Pod (Spring Boot :8080)   │
        │        ▲ LoadBalancer Svc            ▲ LoadBalancer Svc            │
        └────────┼─────────────────────────────┼─────────────────────────────┘
                 │                             │  VPC Peering (TCP 3306)
              Users                            ▼
                                     Amazon RDS (MySQL)
Tech Stack
Layer	Technology
Frontend	React (Vite), served via Nginx
Backend	Java, Spring Boot (REST API)
Database	Amazon RDS – MySQL
Containerization	Docker, Docker Hub
Orchestration	Amazon EKS (Kubernetes)
CI/CD	Jenkins
Infrastructure	AWS EC2, VPC, VPC Peering, eksctl
Screenshots
Application UI
<p align="center"> <img src="docs/images/app-ui.png" alt="EasyCRUD Application UI" width="800"> </p>
Jenkins Pipeline
<p align="center"> <img src="docs/images/jenkins-pipeline.png" alt="Jenkins Pipeline Stage View" width="800"> </p>
Kubernetes Resources (Pods and Services)
<p align="center"> <img src="docs/images/kubectl-pods.png" alt="kubectl get pods and svc output" width="800"> </p>
AWS EKS Cluster
<p align="center"> <img src="docs/images/eks-cluster.png" alt="Amazon EKS Cluster" width="800"> </p>
Architecture Diagram
<p align="center"> <img src="docs/images/architecture.png" alt="Architecture Diagram" width="800"> </p>

Place these image files in the docs/images/ folder of the repository.

Project Structure
EasyCRUD-Updated/
├── docs/
│   └── images/                  # README screenshots
├── backend/
│   ├── Dockerfile
│   ├── backend-deploy.yaml      # Backend Deployment
│   └── src/
├── frontend/
│   ├── Dockerfile
│   ├── frontend-deploy.yml      # Frontend Deployment
│   ├── frontend-svc.yml         # Frontend Service (LoadBalancer)
│   ├── .env                     # Backend API URL
│   └── src/
├── Jenkinsfile                  # CI/CD pipeline definition
└── README.md
Prerequisites
AWS account with permissions for EC2, EKS, RDS, VPC and IAM
An Ubuntu EC2 instance (used as Jenkins/build host)
Docker Hub account
GitHub repository access
Installed on the build host: Java 21, Docker, AWS CLI, kubectl, eksctl, mysql-client
Setup Guide
1. Install Jenkins
bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" \
  | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins

# Initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

Open http://<EC2_PUBLIC_IP>:8080 (or your configured port) and complete the setup wizard. Make sure the security group allows the Jenkins port.

2. Install Docker
bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

# Allow ubuntu and jenkins users to run Docker
sudo usermod -aG docker ubuntu
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
3. Install AWS CLI, kubectl and eksctl
bash
# AWS CLI
sudo apt install -y awscli
aws configure                      # Access key, secret, region: ap-northeast-1
aws sts get-caller-identity        # Verify credentials

# eksctl
curl --silent --location \
  "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
4. Create the EKS Cluster
bash
eksctl create cluster \
  --name eks-cluster \
  --region ap-northeast-1 \
  --version <K8S_VERSION> \
  --nodegroup-name worker-nodes \
  --node-type c7i-flex.large \
  --nodes 1

aws eks update-kubeconfig --name eks-cluster --region ap-northeast-1
kubectl get nodes

Use a Kubernetes version currently supported by EKS in your region.

5. Configure RDS and Network Connectivity

The RDS instance lives in a different VPC than the EKS cluster, so the two VPCs are connected with VPC peering.

Create the RDS MySQL instance and note its endpoint.
Create the application database:
sql
CREATE DATABASE IF NOT EXISTS student_db;
Add routes in both directions using the peering connection:
bash
PCX=<peering-connection-id>

# RDS VPC -> EKS VPC
aws ec2 create-route --region ap-northeast-1 \
  --route-table-id <RDS_ROUTE_TABLE_ID> \
  --destination-cidr-block <EKS_VPC_CIDR> \
  --vpc-peering-connection-id $PCX

# EKS VPC -> RDS VPC (repeat for every EKS route table)
aws ec2 create-route --region ap-northeast-1 \
  --route-table-id <EKS_ROUTE_TABLE_ID> \
  --destination-cidr-block <RDS_VPC_CIDR> \
  --vpc-peering-connection-id $PCX
Allow MySQL from the EKS VPC in the RDS security group:
bash
aws ec2 authorize-security-group-ingress --region ap-northeast-1 \
  --group-id <RDS_SG_ID> --protocol tcp --port 3306 --cidr <EKS_VPC_CIDR>
Test connectivity from inside the cluster:
bash
kubectl run dbtest --rm -it --image=busybox --restart=Never -- \
  nc -zv -w 5 <RDS_ENDPOINT> 3306
6. Build and Push Docker Images
bash
docker login

docker build -t <DOCKERHUB_USER>/easycrud-jenkins:backend  ./backend
docker push  <DOCKERHUB_USER>/easycrud-jenkins:backend

docker build -t <DOCKERHUB_USER>/easycrud-jenkins:frontend ./frontend
docker push  <DOCKERHUB_USER>/easycrud-jenkins:frontend
7. Deploy to Kubernetes
bash
# Backend
kubectl apply -f backend/backend-deploy.yaml

# Frontend
kubectl apply -f frontend/frontend-deploy.yml
kubectl apply -f frontend/frontend-svc.yml

kubectl get pods -o wide
kubectl get svc

Example backend Deployment:

yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: <DOCKERHUB_USER>/easycrud-jenkins:backend
          imagePullPolicy: Always
          ports:
            - containerPort: 8080

Example frontend Deployment:

yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: <DOCKERHUB_USER>/easycrud-jenkins:frontend
          imagePullPolicy: Always
          ports:
            - containerPort: 80
CI/CD Pipeline

The Jenkins pipeline automates the following stages on every push to main:

Stage	Description
Checkout	Pull the latest code from GitHub
Build Images	Build backend and frontend Docker images
Push Images	Push images to Docker Hub
Configure kubectl	aws eks update-kubeconfig for the target cluster
Deploy	kubectl apply the manifests
Rollout Verification	kubectl rollout status deployment/<name> --timeout=180s

Jenkins credentials required

ID (example)	Type	Purpose
dockerhub-creds	Username with password	Push images to Docker Hub
aws-creds	AWS credentials	Access EKS
github-creds	Username with token / SSH	Clone the repository
Configuration

Frontend – frontend/.env

env
VITE_API_URL=http://<BACKEND_LOADBALANCER_DNS>:8080

Backend – database settings (use a Kubernetes Secret / environment variables rather than hard-coding):

Variable	Example
SPRING_DATASOURCE_URL	jdbc:mysql://<RDS_ENDPOINT>:3306/student_db
SPRING_DATASOURCE_USERNAME	admin
SPRING_DATASOURCE_PASSWORD	(from Kubernetes Secret)
Verification
bash
kubectl get pods
kubectl get svc
kubectl logs deploy/backend | grep -E "Started|ERROR|Exception"

# Replace the path with your REST endpoint
curl -i http://<BACKEND_LOADBALANCER_DNS>:8080/api/<resource>

Open the frontend LoadBalancer DNS in a browser to use the application.

Troubleshooting
Symptom	Likely cause / fix
ImagePullBackOff on a pod	Wrong image name/tag or private repo. Verify Docker Hub path and imagePullPolicy.
Backend CrashLoopBackOff	Check kubectl logs <pod> --previous for HikariPool, Access denied, or Unknown database.
Connect timed out to RDS	VPC peering routes missing, or RDS security group does not allow port 3306 from the EKS VPC CIDR.
Unknown database 'student_db'	Run CREATE DATABASE IF NOT EXISTS student_db; on the RDS instance.
docker: permission denied	sudo usermod -aG docker $USER then re-login (newgrp docker). Restart Jenkins for the Jenkins user.
Frontend returns 404 from API	Confirm VITE_API_URL and the controller's @RequestMapping path; rebuild and redeploy the frontend.
git push rejected	git pull --rebase origin main, resolve conflicts, then push.

Useful diagnostics:

bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.lastTimestamp | tail -20
kubectl rollout restart deployment/backend
Cleanup

Avoid ongoing AWS charges when you are done:

bash
kubectl delete -f frontend/
kubectl delete -f backend/backend-deploy.yaml
eksctl delete cluster --name eks-cluster --region ap-northeast-1
# Also remove: RDS instance, VPC peering, EC2 Jenkins host, unused load balancers
Security Notes
Never commit AWS keys, database passwords, or Docker Hub tokens. Use Jenkins credentials and Kubernetes Secrets.
Restrict RDS and Jenkins security groups to required CIDRs only; avoid 0.0.0.0/0.
Rotate the Jenkins initial admin password and enable role-based access.
Prefer IAM roles / IRSA over long-lived access keys.
Author

Bhagwati Patil GitHub: @BhagwatiPatil1410

If you find this project useful, consider giving it a ⭐.
