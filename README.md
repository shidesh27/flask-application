# Flask Application Deployment Using Docker, Amazon ECR and Amazon EKS

## 1. Project Overview

This project demonstrates the containerization and deployment of a Python Flask application using Docker, Amazon Elastic Container Registry (ECR), and Amazon Elastic Kubernetes Service (EKS).

The application is containerized using Docker, pushed to a private Amazon ECR repository, and deployed on an existing EKS cluster using Kubernetes Deployment and LoadBalancer Service.

## 2. Technologies Used

- Python
- Flask
- Docker
- AWS CLI
- Amazon ECR
- Amazon EKS
- Kubernetes
- kubectl
- Git and GitHub
- Ubuntu (WSL)

## 3. Project Structure

```text
flask-assessment/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── README.md
│
└── screenshots/
    ├── 01-environment-setup.png
    ├── 02-flask-application.png
    ├── 03-docker-build.png
    ├── 04-docker-container-test.png
    ├── 05-ecr-image-push.png
    ├── 06-kubernetes-deployment.png
    ├── 07-loadbalancer-service.png
    └── 08-application-verification.png
```

## 4. Environment Setup

Created the project directory and verified the required tools.

```bash
docker --version
aws --version
kubectl version --client
git --version
python3 --version
aws sts get-caller-identity
```

### Screenshot

![Environment Setup](Screenshots/01-environment-setup.png)

## 5. Flask Application Creation

Created a Python Flask application with three endpoints:

- `/` – Displays the application status.
- `/health` – Checks the application health.
- `/info` – Displays application and environment information.

Installed the Flask dependency using `requirements.txt`.

### Screenshot

![Flask Application](Screenshots/02-flask-application.png)

## 6. Docker Image Build

Created a Dockerfile to containerize the Flask application.

Built the Docker image using:

```bash
docker build -t flask-assessment:v1 .
```

Verified the image:

```bash
docker images
```

### Screenshot

![Docker Build](Screenshots/03-docker-build.png)

## 7. Docker Container Testing

Started the Flask application inside a Docker container.

```bash
docker run -d -p 5000:5000 --name flask-container flask-assessment:v1
```

Verified the running container:

```bash
docker ps
```

Tested the application endpoints:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
curl http://localhost:5000/info
```

## 8. Amazon ECR Authentication and Image Push

Authenticated Docker with Amazon ECR using AWS CLI.

```bash
aws ecr get-login-password --region YOUR_AWS_REGION | docker login --username AWS --password-stdin YOUR_ACCOUNT_ID.dkr.ecr.YOUR_AWS_REGION.amazonaws.com
```

Tagged and pushed the Docker image to the private ECR repository.

```bash
docker tag flask-assessment:v1 YOUR_ACCOUNT_ID.dkr.ecr.YOUR_AWS_REGION.amazonaws.com/flask-assessment:v1

docker push YOUR_ACCOUNT_ID.dkr.ecr.YOUR_AWS_REGION.amazonaws.com/flask-assessment:v1
```

Verified the image in ECR:

```bash
aws ecr list-images --repository-name flask-assessment --region YOUR_AWS_REGION
```

### Screenshot

![ECR Image Push](Screenshots/04-ecr-image-push.png)

## 9. Kubernetes Deployment on Amazon EKS

Created a Kubernetes Deployment configuration with two replicas.

The deployment uses the Docker image stored in Amazon ECR and sets the environment variable `APP_ENV=production`.

Applied the deployment:

```bash
kubectl apply -f deployment.yaml
```

Verified deployment and pods:

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl rollout status deployment/flask-deployment
```

### Screenshot

![Kubernetes Deployment](Screenshots/05-kubernetes-deployment.png)

## 10. Kubernetes LoadBalancer Service

Created a Kubernetes Service of type `LoadBalancer` to expose the Flask application externally.

Applied the service:

```bash
kubectl apply -f service.yaml
```

Verified the service:

```bash
kubectl get svc
```

The service exposes port 80 and forwards traffic to the Flask container on port 5000.

### Screenshot

![LoadBalancer Service](Screenshots/06-loadbalancer-service.png)

## 11. Application Verification

After the LoadBalancer receives an external address, tested the application using:

```bash
curl http://YOUR_LOADBALANCER_ADDRESS/
curl http://YOUR_LOADBALANCER_ADDRESS/health
curl http://YOUR_LOADBALANCER_ADDRESS/info
```

Verified that the application was accessible through the external LoadBalancer endpoint.

### Screenshot

![Application Verification](Screenshots/07-application-verification.png)

## 12. Project Outcome

Successfully demonstrated the following deployment workflow:

1. Created a Python Flask application.
2. Containerized the application using Docker.
3. Built and tested the Docker image locally.
4. Authenticated with Amazon ECR.
5. Pushed the versioned Docker image to a private ECR repository.
6. Deployed the application on Amazon EKS.
7. Configured two Kubernetes replicas.
8. Exposed the application through a LoadBalancer Service.
9. Verified application endpoints.

## 13. Author

**Shidesh Sunil Patil**

GitHub: https://github.com/shidesh27

