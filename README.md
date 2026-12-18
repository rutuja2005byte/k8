# Joke App

A simple Python Flask application that displays random jokes. The application is containerized using Docker and deployed on Kubernetes.

## Features

- Displays random jokes.
- Runs inside a Docker container.
- Kubernetes Deployment with multiple replicas.
- NodePort Service for accessing the application.
- Displays the hostname of the serving container.

## Tech Stack

- Python
- Flask
- Docker
- Kubernetes
- YAML

## Run Locally

```bash
pip install flask
python app.py
```

Open `http://localhost:8080` in your browser.

## Run with Docker

```bash
docker build -t joke-app:2.0 .
docker run -p 8080:8080 joke-app:2.0
```

## Deploy on Kubernetes

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Check the resources:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

Access the application using your Kubernetes NodePort configuration.

## Project Structure

```text
Joke-App/
├── app.py
├── Dockerfile
├── deployment.yaml
├── service.yaml
└── README.md
```

## Learning Objectives

This project demonstrates basic containerization and Kubernetes concepts, including Deployments, Pods, replicas, and Services.
