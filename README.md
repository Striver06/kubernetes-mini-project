# Kubernetes Mini Project – Web Application Deployment

## Tools Used
- Kubernetes
- Minikube
- Docker
- kubectl
- Nginx

## Features
- Declarative YAML configuration
- Scalable deployment
- NodePort service exposure
- ConfigMap usage
- Self-healing pods
- Metrics monitoring

## How to Run
```bash
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
minikube service web-nginx-svc
