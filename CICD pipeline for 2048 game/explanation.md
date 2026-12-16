# 🎮 CI/CD Pipeline for the 2048 Game on AWS

> Push code to GitHub. CodePipeline builds a Docker image, stores it in ECR, and deploys it to ECS Fargate — automatically.

![AWS](https://img.shields.io/badge/AWS-DevOps-FF9900?logo=amazonaws&logoColor=white)
![CodePipeline](https://img.shields.io/badge/AWS-CodePipeline-FF9900?logo=amazonaws&logoColor=white)
![CodeBuild](https://img.shields.io/badge/AWS-CodeBuild-FF9900?logo=amazonaws&logoColor=white)
![Amazon ECR](https://img.shields.io/badge/Amazon-ECR-FF9900?logo=amazonaws&logoColor=white)
![Amazon ECS](https://img.shields.io/badge/Amazon-ECS-FF9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## 📖 Overview

The 2048 game is a static web application, but deploying it by hand every time is slow and error-prone. This project packages the game in a Docker container and ships it through a fully automated AWS CI/CD pipeline.

When code is pushed to the repository, **AWS CodePipeline** picks up the change. **AWS CodeBuild** builds a Docker image using `buildspec.yml`, authenticates to **Amazon ECR**, pushes the image, and generates an `imagedefinitions.json` file. CodePipeline then hands that file to **Amazon ECS**, which rolls out a new Fargate task using the updated image.

**The result:** every commit can become a live deployment with no manual Docker commands.

### ✨ What It Does

- 🐳 Packages the game as a lightweight Nginx container
- 📦 Stores Docker images in Amazon ECR
- 🔨 Builds the image automatically with CodeBuild
- 🔄 Orchestrates source, build, and deploy stages with CodePipeline
- 🚀 Deploys to ECS Fargate without managing servers
- 📊 Captures build and deployment logs in CloudWatch
- 🛡️ Uses IAM roles instead of stored credentials

---

## 🏗️ Architecture

```mermaid
flowchart LR
    D[👨‍💻 Developer Push<br/>GitHub] --> CP[🔄 AWS CodePipeline]
    CP --> CB[🔨 AWS CodeBuild]
    CB -->|docker build| IMG[🐳 Docker Image]
    IMG -->|docker push| ECR[📦 Amazon ECR]
    CB -->|imagedefinitions.json| CP
    CP -->|Deploy| ECS[🚀 Amazon ECS<br/>Fargate Service]
    ECR -->|Pull Image| ECS
    ECS --> ALB[🌐 Application Load Balancer]
    ALB --> U[🎮 Players]
```

### 🔄 Pipeline Stages

1. **Source** — CodePipeline detects a new commit in the GitHub repository.
2. **Build** — CodeBuild runs `buildspec.yml` in a Docker-enabled environment.
3. **Authenticate** — CodeBuild logs in to Amazon ECR with a temporary token.
4. **Build image** — Docker builds the game image from the `Dockerfile`.
5. **Push image** — The tagged image is pushed to the ECR repository.
6. **Create definitions** — CodeBuild writes `imagedefinitions.json` for ECS.
7. **Deploy** — CodePipeline updates the ECS service with the new image.
8. **Serve** — ECS Fargate runs the container behind a load balancer.

---

## 🛠️ Services Used

| Service | Role |
|---|---|
| AWS CodePipeline | Orchestrates source, build, and deploy stages |
| AWS CodeBuild | Builds and pushes the Docker image |
| Amazon ECR | Stores the container image |
| Amazon ECS (Fargate) | Runs the container without managing EC2 |
| Application Load Balancer | Routes player traffic to the ECS service |
| AWS IAM | Grants scoped permissions to the pipeline |
| Amazon CloudWatch | Stores build and runtime logs |

---

## 📁 Project Structure

```text
CICD pipeline for 2048 game/
├── js/
│   └── game logic
├── meta/
│   └── icons and metadata
├── style/
│   └── stylesheets
├── test/
│   └── test files
├── Dockerfile
├── buildspec.yml
├── index.html
└── README.md
```

---

## 🐳 Dockerfile

The game is a set of static files, so Nginx serves it directly.

```dockerfile
# Use the official Nginx image as the base
FROM public.ecr.aws/nginx/nginx:1.25

# Copy the 2048 game files to the Nginx web root
COPY . /usr/share/nginx/html

# Expose the default Nginx HTTP port
EXPOSE 80

# Start Nginx when the container starts
CMD ["nginx", "-g", "daemon off;"]
```

### Why This Works

- `public.ecr.aws/nginx/nginx:1.25` pulls from Amazon ECR Public, which avoids Docker Hub rate limits during CodeBuild runs.
- `COPY .` places `index.html`, `js/`, `style/`, and `meta/` into the Nginx web root.
- Port `80` must match the container port in the ECS task definition.
- `daemon off;` keeps Nginx in the foreground so the container stays alive.

---

## 🔨 buildspec.yml

`buildspec.yml` tells CodeBuild how to log in, build, tag, push, and prepare the ECS deployment file.

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

  build:
    commands:
      - echo Building the Docker image...
      - docker build -t <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo:latest .
      - echo Tagging the Docker image...
      - docker tag 2048-game-repo:latest <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo:latest

  post_build:
    commands:
      - echo Pushing the Docker image to Amazon ECR...
      - docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo:latest
      - echo Creating imagedefinitions.json file for ECS deployment...
      - echo '[{"name":"2048-container","imageUri":"<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo:latest"}]' > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

### What Each Phase Does

| Phase | Purpose |
|---|---|
| `pre_build` | Logs in to ECR for the `us-east-1` region |
| `build` | Builds the image and applies the ECR repository tag |
| `post_build` | Pushes the image and writes `imagedefinitions.json` |
| `artifacts` | Passes the image definition to the deploy stage |

> Replace `<ACCOUNT_ID>` with your 12-digit AWS account ID. The original file hardcodes the account ID and region, which works for a personal lab but is not ideal for a public repository.

---

## 📦 imagedefinitions.json

ECS reads this file to know which image the container should run:

```json
[
  {
    "name": "2048-container",
    "imageUri": "123456789012.dkr.ecr.us-east-1.amazonaws.com/2048-game-repo:latest"
  }
]
```

The `name` must match the container name in the ECS task definition exactly. A mismatch causes the deployment to fail even when the image push succeeds.

---

## 🚀 Setup Guide

### Prerequisites

- An AWS account
- Docker installed locally
- AWS CLI configured
- A GitHub repository containing the game

### 1. Create the ECR Repository

Create a private repository named `2048-game-repo` in `us-east-1`, the same region used by the buildspec.
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 10 57 45 AM" src="https://github.com/user-attachments/assets/146cd6df-1f01-47ce-8bc2-fe1fd0d5c747" />

### 2. Create the ECS Cluster and Service

- Cluster: `2048-game-cluster`
- Launch type: **Fargate**
- Container name: `2048-container`
- Container port: `80`
- CPU and memory: 0.25 vCPU and 0.5 GB is enough for a static site

Attach a load balancer so players can reach the game.
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 11 13 57 AM" src="https://github.com/user-attachments/assets/f34c36a2-e77b-4aa7-a12a-fc9e9c2132e8" />

### 3. Create the CodeBuild Project

- Source: GitHub repository
- Environment: managed image with Docker support
- Privileged mode: **enabled**
- Buildspec: `buildspec.yml`
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 1 21 25 PM" src="https://github.com/user-attachments/assets/67a43606-3418-41b8-ac13-fe21fb882847" />

### 4. Create the CodePipeline

| Stage | Action |
|---|---|
| Source | GitHub repository, `main` branch |
| Build | CodeBuild project |
| Deploy | Amazon ECS, cluster `2048-game-cluster`, service `2048-service` |
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 4 27 35 PM" src="https://github.com/user-attachments/assets/e871dbd3-8f2e-4278-97ab-5bb3bb414d28" />

### 5. Connect GitHub

Use a CodePipeline GitHub connection or a personal access token. A connection is safer because it avoids long-lived credentials.

### 6. Run the Pipeline

Push a commit to `main`. Watch the pipeline pass Source, Build, and Deploy. When it turns green, open the load balancer DNS name and play the game.

---

## 🔐 IAM Permissions

The CodeBuild role needs:

| Service | Actions |
|---|---|
| ECR | `ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, `ecr:PutImage`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`, `ecr:CompleteLayerUpload` |
| CloudWatch Logs | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` |
| S3 | Access to the pipeline artifact bucket |

The CodePipeline role needs permission to start CodeBuild, read artifacts, and call `ecs:UpdateService` and `ecs:DescribeServices` on the specific service.

> Scope ECS permissions to the exact cluster and service ARN instead of granting full ECS access.

---

## 🧪 Testing Checklist

| Test | Expected Result |
|---|---|
| Push a commit to `main` | Pipeline starts automatically |
| Build stage | Docker image builds without errors |
| ECR console | New `latest` image appears in `2048-game-repo` |
| Deploy stage | ECS service reaches a steady state |
| Load balancer URL | The 2048 game loads and is playable |
| CloudWatch logs | Build and container logs are visible |
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 12 38 13 PM" src="https://github.com/user-attachments/assets/2608e3ed-9250-4067-8896-f8ca10f1d697" />
---

## 🧩 Troubleshooting

- **`CannotPullContainerError`:** The execution role cannot read from ECR, or the image URI is wrong.
- **Image pull times out:** The Fargate task has no route to ECR. Check subnets, security groups, and the NAT gateway.
- **Deploy fails with a missing image:** Confirm `imagedefinitions.json` was created as an artifact.
- **Container name mismatch:** `2048-container` must match the task definition exactly.
- **Docker permission denied in CodeBuild:** Enable privileged mode.
- **`docker: command not found`:** Use a CodeBuild image with Docker installed.
- **Pipeline does not trigger:** Check the GitHub connection and branch filter.
- **Game loads without styles:** Confirm `COPY .` includes the `style` folder in the image.
<img width="1440" height="900" alt="Screenshot 2026-09-01 at 3 19 44 PM" src="https://github.com/user-attachments/assets/4c98439b-6688-40fb-9104-7f0f94d12c07" />
---

## 💡 What I Learned

- How CodePipeline connects source, build, and deploy stages
- How CodeBuild reads `buildspec.yml` and runs Docker commands
- How to authenticate to ECR with a temporary login token
- How ECS uses `imagedefinitions.json` to pick the new image
- Why container names must match between the task definition and build output
- How Fargate runs containers without managing EC2 instances
- How to debug image pull and networking failures in ECS

---

## 🚧 Future Improvements

- [ ] Move the account ID and region into CodeBuild environment variables
- [ ] Use immutable image tags instead of `latest`
- [ ] Add automated game tests to the build stage
- [ ] Enable ECR image scanning
- [ ] Add a manual approval stage before production
- [ ] Define the pipeline with CloudFormation or Terraform
- [ ] Add staging and production environments
- [ ] Configure ECS service autoscaling
- [ ] Add HTTPS with an ACM certificate
- [ ] Add CloudWatch alarms for failed deployments

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

<p align="center">Commit, build, ship, play 🎮☁️</p>
