# Containers & Kubernetes

## 🧠 Explained Simply

A container is a lunchbox: your app plus everything it needs, packed so it works anywhere. Kubernetes is the cafeteria manager that decides where lunchboxes go, replaces dropped ones, and adds more when it gets busy.

## 🔑 Key Concepts

- Images vs containers
- Dockerfile basics
- Pods, Deployments, Services
- Scaling & self-healing
- ConfigMaps & Secrets

## 🛠️ Lab

**Goal:** Run a web app with 3 replicas, delete one pod, and watch Kubernetes replace it.

```bash
kubectl apply -f manifests/
kubectl get pods -w
kubectl delete pod <one-pod-name>
```

## 🎥 Watch

- TikTok: _link coming soon_
- Instagram: _link coming soon_
- YouTube: _link coming soon_

## ➡️ Next

[CI/CD](../06-ci-cd/)
