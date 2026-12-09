# Cloud-Native E-Commerce Deployment on Kubernetes (OpenStack & Rancher)

A production-style, multi-tier e-commerce platform deployed on a self-managed Kubernetes cluster running on OpenStack IaaS. The project demonstrates infrastructure provisioning, persistent NFS storage, external PostgreSQL database integration, Helm chart deployments, and Ingress-based HTTP routing.

## Architecture Overview
```
[Client / Browser]
       │  (HTTP: pacman.example.com / evershop.example.com)
       ▼
[OpenStack Floating IP & Ingress Controller]
       │
       ├───► [Service: rancher-pacman] ──► [Pacman Pod]
       │
       └───► [Service: evershop:3000] ──► [EverShop Deployment]
                                                │
                                                ▼
                                  [Bitnami PostgreSQL StatefulSet]
                                                │
                                                ▼
                                  [NFS Subdir External Provisioner]
                                  (PersistentVolumeClaim -> NFS Share)
```

## Tech Stack

* **Cloud Infrastructure (IaaS):** OpenStack (Virtual Machines, Floating IP, Security Groups, Terraform)
* **Container Orchestration:** Kubernetes & Rancher
* **Package Management:** Helm (Bitnami PostgreSQL & Custom EverShop Helm Chart)
* **Database:** PostgreSQL 18 (Dedicated database, user roles, and schema ownership)
* **Storage:** Dynamic PersistentVolumes backed by NFS (`nfs-subdir-external-provisioner`)
* **Networking:** Kubernetes Ingress Controller (Host-based virtual routing)

## Key Implementation Highlights

1. **Dynamic Persistent Storage:** Configured an NFS-backed `StorageClass` so stateful workloads (such as PostgreSQL) retain data across pod restarts and rescheduling.
2. **Decoupled Stateful Database:** Deployed PostgreSQL independently via Helm (`StatefulSet`), provisioned a dedicated `evershopdb` database and `evershopuser` role, and connected EverShop via internal cluster DNS (`evershop-postgresdb-postgresql:5432`).
3. **Multi-Service Ingress Routing:** Configured a unified Ingress resource (`proxy-ingress-rancher`) to route traffic by hostname (`evershop.example.com` and `pacman.example.com`) through a single entry point.

## Repository Structure

* `manifests/ingress.yaml` — Multi-host Ingress routing configuration
* `manifests/evershop-deployment.yaml` — EverShop application Deployment and environment configuration
* `manifests/services.yaml` — ClusterIP and LoadBalancer Service definitions
* `manifests/storageclass.yaml` — Dynamic NFS StorageClass configuration
