# **Go Web App Deployment on Amazon EKS using GitHub Actions & Argo CD**

## 🚀 **Overview**

This project demonstrates a **production-ready, fully automated CI/CD and GitOps pipeline** built using modern cloud-native technologies.
A single Go web application is containerized, pushed to **Docker Hub**, deployed on **Amazon EKS**, and continuously delivered using a **GitOps workflow powered by Argo CD** and **Helm**.

The pipeline automates the entire application delivery lifecycle — from development → Continuous Integration (CI) with GitHub Actions → Docker image build and tag → Helm chart update → GitOps-based Continuous Deployment (CD) to Kubernetes — all without manual intervention.

---
# 🏗️ **Architecture**

<img width="1710" height="508" alt="image" src="https://github.com/user-attachments/assets/465b3a48-8331-49b3-8c05-5e1e937069ef" />


### **End-to-end flow:**

**Developer → GitHub Repo → GitHub Actions CI → Docker Hub → Helm Chart → Argo CD → Amazon EKS → AWS Load Balancer → NGINX Ingress Controller → → End User**

---
# 🛠️ **Tools Used**

* Amazon EKS
* AWS Load Balancer (provisioned via Service type LoadBalancer)
* NGINX Ingress Controller
* GitHub Actions
* Argo CD
* Helm
* Docker
* Docker Hub
* Go Web Application
* Kubernetes Manifests
* Helm Charts
---
# 📁 **Folder Structure**

```
.
├── .github/
│   └── workflows/
│       └── ci.yaml
│
├── helm/
│   └── chart/               
│
├── k8s/
│   ├── deployment.yaml          
│   ├── service.yaml           
│   └── ingress.yaml       
├── static/
│   ├── home.html
│   ├── about.html
│   ├── contact.html
│   └── courses.html
├── docs/
│   ├── Architecture Diagram.png            
│   └── screenshots/                
│       ├── 1. GitHub Actions CI Workflow          
│       ├── 2. Docker Hub Repository       
│       ├── 3. Argo CD            
│       ├── 4. Amazon EKS Workloads (Pods Running)
│       └── 5. Application Accessible in Browser
│
├── Dockerfile               # Docker image build specification
├── go.mod                   # Go module file
├── main.go                  # Application source code
├── main_test.go             # Unit tests
└── README.md                # Project documentation
```
---
# 🔄 **CI/CD Pipeline Flow**

* Developer pushes code → GitHub triggers GitHub Actions
* GitHub Actions builds and tests the Go application
* GitHub Actions builds a Docker image, tags it with the commit SHA, and pushes it to Docker Hub
* GitHub Actions updates the Helm chart with the new image tag
* Argo CD detects the Helm chart changes and syncs them to Amazon EKS
* Argo CD deploys the updated Helm release and EKS rolls out new pods
* EKS provisions an external AWS Load Balancer for the ingress controller
* AWS Load Balancer forwards traffic to the NGINX Ingress Controller
* NGINX routes requests to the Kubernetes Service and application Pods
* End user accesses the application via the Load Balancer DNS
---
# Screenshots

Below are the key screenshots for the CI/CD and deployment process. Click each section to expand.

---

<details>
<summary>🔵 1. CI Pipeline Run (GitHub Actions)</summary>

<img width="1412" height="556" alt="2  GitHub Actions CI Workflow" src="https://github.com/user-attachments/assets/cdb13d9b-55b1-4402-9bae-e9ec57c23651" />

</details>

---

<details>
<summary>🔵 2. Docker Hub – Image Pushed</summary>

![dockerhub](path-to-your-image)

</details>

---

<details>
<summary>🔵 3. Argo CD – Application Synced</summary>

![argocd](path-to-your-image)

</details>

---

<details>
<summary>🔵 4. EKS Workloads – Pod Status</summary>

![eks-pods](path-to-your-image)

</details>

---

<details>
<summary>🔵 5. Application Load Balancer (Ingress)</summary>

![alb](path-to-your-image)

</details>

---

## 🎉 Conclusion

This project showcases a fully automated, production-ready DevOps pipeline built using modern cloud-native tools and GitOps best practices.

It demonstrates:

* **GitHub Actions** for seamless continuous integration and automated image builds
* **Docker & Docker Hub** for containerization and image distribution
* **Argo CD** for continuous delivery with declarative GitOps workflows
* **Amazon EKS** for secure and scalable Kubernetes orchestration
* **AWS Load Balancer (Ingress)** for exposing the application to the internet



