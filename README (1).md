# 🚀 CI/CD Pipeline for a Containerized Web App on AWS EKS

A Jenkins pipeline that builds a static website into a Docker image, pushes it to Docker Hub and deploys it to Amazon EKS. A GitHub webhook starts the pipeline on every push.

The website uses the [Waso Strategy template from Tooplate](https://www.tooplate.com/). This project is about the deployment pipeline, not the website design.

## 🏗️ Architecture

![Architecture diagram](architecture.svg)

## 🛠️ Tech Stack

AWS (EC2, EKS, IAM) · Jenkins · Docker · Docker Hub · Kubernetes · GitHub Webhooks · Apache · Ubuntu 24.04

## 🔄 Pipeline Stages

| Stage | What it does |
|---|---|
| Clone Code | Pulls the latest code from GitHub |
| Build Docker Image | Builds the image and tags it with the build number and `latest` |
| Push to DockerHub | Pushes both tags |
| Configure AWS & EKS | Verifies the AWS identity and updates kubeconfig |
| Deploy to EKS | Applies the manifests, sets the new image and waits for the rollout |

## ⚙️ Setup

Region: `ap-south-1` (Mumbai)

1. **Jenkins server:** launch an Ubuntu 24.04 EC2 instance. Install Java 21, Jenkins, Docker, Git, AWS CLI and `kubectl`.
2. **Docker access:** `sudo usermod -aG docker jenkins`, then restart Jenkins.
3. **Security group:** open port 8080, restricted to trusted IPs and GitHub webhook IP ranges.
4. **EKS:** create a cluster named `cluster1` (version 1.33) with a managed node group.
5. **Cluster access:** add an IAM access entry for the identity Jenkins uses.
6. **Jenkins plugins:** install *AWS Credentials*.
7. **Jenkins credentials:**
   - `docker-creds`: Docker Hub username and password or access token
   - `aws-creds`: AWS access key
8. **Kubernetes manifests:** place `deployment.yml` and `service.yml` in `/k8s` on the Jenkins server.
9. **Webhook:** in the GitHub repository, add `http://<jenkins-ip>:8080/github-webhook/`.
10. **Job:** create a Pipeline job, enable the GitHub hook trigger and add the pipeline script.

## ✅ Verify

```bash
kubectl get nodes
kubectl get pods
kubectl get service waso-service
```

Open the load balancer DNS name shown under `EXTERNAL-IP` in a browser.

## 🧩 Challenges and Solutions

| Challenge | Solution |
|---|---|
| Jenkins could not run Docker commands | Added the `jenkins` user to the `docker` group and restarted Jenkins and Docker |
| `aws configure` failed because the AWS CLI was not installed | Installed AWS CLI v2 on the server |
| Jenkins could not access the EKS cluster | Added an IAM access entry with cluster admin policy and set up kubeconfig for the `jenkins` user |
| The EKS API server was not reachable from Jenkins | Allowed port 443 in the cluster security group |

## 💡 Notes and Improvements

This is a practice setup. For production use:

- Give IAM identities only the permissions they need, and use IAM roles instead of access keys.
- Do not give the `jenkins` user passwordless sudo.
- Keep Kubernetes manifests in the Git repository.
- Put Jenkins behind HTTPS.

## 🧹 Cleanup

Delete the Kubernetes service, node group, EKS cluster and EC2 instances after testing to avoid charges.

```bash
kubectl delete -f /k8s/
```

## 👤 Author

**Aniket Nerkar** · [GitHub](https://github.com/AniketN11)
