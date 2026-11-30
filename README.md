# YelpCamp – 3-Tier DevSecOps CI/CD Pipeline on AWS EKS

This web application allows users to add, view, access, and rate campgrounds by location. It is based on "The Web Developer Bootcamp" by Colt Steele, but includes several modifications and bug fixes. The application leverages a variety of technologies and packages, such as:

- **Node.js with Express**: Used for the web server.
- **Bootstrap**: For front-end design.
- **Mapbox**: Provides a fancy cluster map.
- **MongoDB Atlas**: Serves as the database.
- **Passport package with local strategy**: For authentication and authorization.
- **Cloudinary**: Used for cloud-based image storage.
- **Helmet**: Enhances application security.
- ...

## Setup Instructions

To get this application up and running, you'll need to set up accounts with Cloudinary, Mapbox, and MongoDB Atlas. Once these are set up, create a `.env` file in the same folder as `app.js`. This file should contain the following configurations:

```sh
CLOUDINARY_CLOUD_NAME=[Your Cloudinary Cloud Name]
CLOUDINARY_KEY=[Your Cloudinary Key]
CLOUDINARY_SECRET=[Your Cloudinary Secret]
MAPBOX_TOKEN=[Your Mapbox Token]
DB_URL=[Your MongoDB Atlas Connection URL]
SECRET=[Your Chosen Secret Key] # This can be any value you prefer
```

## 📐 Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub]
    GH --> J[Jenkins]
    J --> SQ[SonarQube<br/>Code Analysis + Quality Gate]
    J --> DB[Docker Build]
    DB --> TV[Trivy<br/>Image Scan]
    TV --> DH[Docker Hub]
    DH --> EKS[AWS EKS<br/>namespace: webapps]
    EKS --> LB[AWS Load Balancer]
    LB --> U[Users]
    EKS --> MON[Prometheus + Grafana]
    EKS --> ATLAS[(MongoDB Atlas)]
    J -->|status email| MAIL[Gmail SMTP]
```

## 🧰 Tech Stack

| Category | Tools |
|---|---|
| Cloud | AWS (EC2, EKS, VPC, ELB, IAM) |
| IaC | Terraform |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Security | Trivy |
| Containers | Docker, Docker Hub |
| Orchestration | Kubernetes (EKS), Helm |
| Monitoring | Prometheus, Grafana (kube-prometheus-stack) |
| Notifications | Gmail SMTP |

## ✅ Prerequisites

- AWS account with an IAM user/role for EKS
- EC2 instance (t2.large recommended) with: Jenkins, Docker, SonarQube, Trivy, kubectl, AWS CLI, Terraform, Helm
- Docker Hub account
- MongoDB Atlas cluster, Cloudinary account, Mapbox token

### 1. Create the EKS Cluster with Terraform

```bash
cd Eks-terraform
terraform init
terraform plan
terraform apply -auto-approve

aws eks update-kubeconfig --name EKS_CLOUD --region us-east-1
kubectl get nodes

 ⚠️ The node group must use subnets from the **same VPC** as the cluster.

### 2. Create Namespace, Service Account & RBAC for Jenkins

```bash
kubectl create namespace webapps
kubectl create serviceaccount jenkins -n webapps
kubectl apply -f role.yaml          # Role: app-role
kubectl apply -f rolebinding.yaml   # RoleBinding: app-rolebinding
kubectl apply -f secret.yaml        # SA token secret

kubectl -n webapps get secret mysecretname -o jsonpath='{.data.token}' | base64 -d; echo
### 3. Configure Jenkins

**Plugins:** SonarQube Scanner, Docker Pipeline, Kubernetes CLI, Email Extension, Workspace Cleanup

**Credentials**
| ID | Type | Purpose |
|---|---|---|
| `SonarQube` | Secret text | SonarQube token |
| `DockerHub` | Username + password | Docker Hub login (access token) |
| `Kubernetes` | Secret text | EKS service account token |
| `gmail-creds` | Username + password | Gmail address + App Password |

**System configuration**
- *SonarQube servers* → Name `mysonar`, URL `http://<sonarqube-ip>:9000`
- *Tools* → SonarQube Scanner named `mysonar`
- *E-mail Notification* → `smtp.gmail.com`, port `465`, SSL

### 4. SonarQube Webhook

SonarQube → **Administration → Configuration → Webhooks → Create**
```
http://<jenkins-ip>:8080/sonarqube-webhook/

### 5. Application Secrets

Base64-encode each value and put it in `Manifests/secret.yaml`:
```bash
echo -n 'your-value' | base64
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: yelp-camp-secrets
type: Opaque
data:
  CLOUDINARY_CLOUD_NAME: <base64>
  CLOUDINARY_KEY: <base64>
  CLOUDINARY_SECRET: <base64>
  MAPBOX_TOKEN: <base64>
  DB_URL: <base64>
  SECRET: <base64>
```

> 🔒 **Never commit real secrets to GitHub.** Use placeholders in the repo and create the real secret with `kubectl create secret` or Jenkins credentials.
> URL-encode special characters in the MongoDB password (e.g. `@` → `%40`).
> Allow your EKS node IPs (or `0.0.0.0/0` for testing) in **Atlas → Network Access**.

## 🔄 Jenkins Pipeline

| # | Stage | Description |
|---|---|---|
| 1 | CleanWs | Clean the workspace |
| 2 | Code | Checkout from GitHub |
| 3 | CQA | SonarQube static code analysis |
| 4 | Quality Gates | Wait for SonarQube webhook result |
| 5 | Build | `docker build` the image |
| 6 | Image Scan | Trivy vulnerability scan |
| 7 | Push | Push image to Docker Hub |
| 8 | Deploy on EKS | `kubectl apply -f Manifests/` |
| — | Post | Email build status |

```groovy

pipeline {
    agent any
    environment{
        scannerHome = tool'mysonar'
    }
    stages {
        stage('CleanWs') {
            steps {
                cleanWs ()
            }
        }
        stage('Code'){
            steps{
                git branch: 'main', url: 'https://github.com/Firoj0077/3-Tier-Full-Stack-Website.git'
            }
        }
        stage('CQA'){
            steps{
                withSonarQubeEnv('mysonar'){
                    sh '${scannerHome}/bin/sonar-scanner -Dsonar.projectName=CammApp -Dsonar.projectKey=MyProject'
                }
            }
        }
        stage('Quality Gates'){
            steps{
                script{
                    waitForQualityGate abortPipeline: false, credentialsId: 'SonarQube'
                }
            }
        }
        stage('Build'){
            steps{
                sh'docker build -t firoj007/finalcamp:v1 .'
            }
        }
        stage('Image Scan'){
            steps{
                sh'trivy image firoj007/finalcamp:v1'
            }
        }
        stage('Push'){
            steps{
                script{
                    withDockerRegistry(credentialsId: 'DockerHub'){
                        sh 'docker push firoj007/finalcamp:v1'
                    }
                }
            }
        }
        stage('DeplyonEKS'){
            steps{
                withKubeCredentials(kubectlCredentials: [[caCertificate: '', clusterName: 'EKS_CLOUD', contextName: '', credentialsId: 'Kubernetes', namespace: 'webapps', serverUrl: 'https://C7C36896F37BEEF526AEE380B80A5F70.gr7.us-east-1.eks.amazonaws.com']]) {
                    sh 'kubectl apply -f Manifests/'
                }
            }
        }
    }
    post {
    always {
        mail(
            to: 'firojskjhs2@gmail.com',
            subject: "Pipeline Status",
            body: "${currentBuild.currentResult}: Job ${env.JOB_NAME}\nBuild ${env.BUILD_NUMBER}\nMore info at: ${env.BUILD_URL}"
        )
    }
    }
}

## Kubernetes Manifests
| Manifest | Purpose |
|---|---|
| **Secret** | App environment variables (DB, Cloudinary, Mapbox) |
| **Deployment** | 3 replicas, pod anti-affinity, resource limits, readiness & liveness probes |
| **Service** | `LoadBalancer`, port 80 → container port 3000 |
| **HPA** | Autoscale 3–10 pods at 70% CPU |
| **PodDisruptionBudget** | Keep at least 2 pods available during disruptions |
| **ResourceQuota** | Namespace caps: 20 pods, 4/8 CPU, 8/16 Gi memory |
| **LimitRange** | Default container requests/limits |

Access the app:
```bash
kubectl get svc yelp-camp-service -n webapps
# open http://<EXTERNAL-IP>
```

## 📊 Monitoring (Prometheus + Grafana)

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash

# Add repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack (includes Grafana)
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# Expose Grafana and Prometheus
kubectl patch svc prometheus-grafana -n monitoring -p '{"spec":{"type":"LoadBalancer"}}'
kubectl patch svc prometheus-kube-prometheus-prometheus -n monitoring -p '{"spec":{"type":"LoadBalancer"}}'
kubectl get svc -n monitoring

# Grafana admin password (user: admin)
kubectl get secret prometheus-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

Internal Prometheus URL (Grafana data source):
```
http://prometheus-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090
```

# Results
**Shaik Firoj**
<img width="959" height="499" alt="Screenshot 2026-11-30 125828" src="https://github.com/user-attachments/assets/061a614d-3717-4b13-a6a0-d54837515ab5" />

<img width="956" height="527" alt="Screenshot 2026-11-30 160247" src="https://github.com/user-attachments/assets/91b73de1-a1f8-4d5c-b3a2-6654a89e332b" />

<img width="956" height="527" alt="Screenshot 2026-11-30 160247" src="https://github.com/user-attachments/assets/fdb600dc-9cae-49f9-977c-7ceb726ed9fd" />

<img width="956" height="538" alt="Screenshot 2026-11-30 160929" src="https://github.com/user-attachments/assets/0d69e5b7-5d7a-4510-94ea-650b04ba7314" />

**Shaik Firoj**
GitHub: [Firoj0077](https://github.com/Firoj0077) · Docker Hub: [firoj007](https://hub.docker.com/u/firoj007)






