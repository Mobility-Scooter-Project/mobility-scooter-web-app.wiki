# Introduction
Welcome to the Mobility Scooter Web App (MSWA) wiki! Below is an overview of the project, its goals, and links to documentation.

## Overview
The Mobility Scooter Project (MSP) is an initiative led by Dr. Tingten Chen at Cal Poly Pomona that aims to use AI and machine learning to analyze mobility scooter pateint data and to build software that aids research and development related to mobility scooters. The MSWA is a subproject of this lab, and focuses on building a web application that can manage and make predictions on patients posture data, with a secondary function being to provide training to physical therapy students.

## Apps
The MSWA is divided into the following submodules found in this monorepo:
- Backend API, a [Hono.js](https://hono.dev/) API targeting Node.js 20
- Video Worker, a Python app that processes videos with [Yolo v11](https://github.com/ultralytics/ultralytics)
- Web, a [Remix.js](https://github.com/remix-run/remix) Web Application targeting Node.js 20

Each repo has a README that contains information on running and testing each application.

### Docker Compose
The root of this repo contains a [docker-compose](https://docs.docker.com/compose/) file that can be used to recreate our production environment locally. It is necessary to run for every repo. A couple common issues are described below:

- If you have postgres or another one of the services running outside of docker-compose, suspend it to prevent port conflicts
- If you cannot start the containers, run `docker-compose down`
- If the issue presists, run `docker-compose down -v` **This will delete all volumes, you will have to reseed your database after this.**

## Infrastructure
The MSWA is structured as a monorepo of monolithic services. The infrastructure repo and information can be found [here](https://github.com/Mobility-Scooter-Project/mobility-scooter-web-infra). This is a WIP and will be updated as necessary:
- [TimescaleDB](https://github.com/timescale/timescaledb) [(Postgres)](https://www.postgresql.org/), our primary datastore
- [Redis](https://github.com/redis/redis), for caching and ratelimiting
- [RabbitMQ](https://www.rabbitmq.com/), for sending jobs to Video Workers
- [Vault](https://github.com/hashicorp/vault), for storing temporary user credentials such as OTPs, reset password tokens, etc. In production this also stores object encryption keys.
- (Local Development Only) [Minio](https://github.com/minio/minio) , for storing videos and other user-uploaded files.
- (WIP) (Production Only) [Postfix](https://github.com/bokysan/docker-postfix), for sending account confirmation and reset password emails.
- (WIP) (Production Only) [k3s](https://k3s.io/), for scaling our services
- (WIP) (Production Only) [ArgoCD](https://argo-cd.readthedocs.io/en/stable/), a Kubernettes compatible GitOps tool for deploying our statless services
- (WIP) (Production Only) [Terraform](https://github.com/hashicorp/terraform), for managing and deploying our stateful infrastructure (eg. databases, vault, redis, etc)

## Architecture
Below is a diagram of our infrastructure. MSWA uses the Backend-for-Frontend pattern (BFF), where each frontend instance receive its own API key to access the backend. The backend can only be accessed from Remix loaders and actions.

![image](https://github.com/user-attachments/assets/144243ce-6955-4e3a-9264-3e8313bc55cf)

Key:
- Rectangles -> apps within this repo
- Circles -> persistent data stores
- Diamonds -> not-fully-persisted data or non data related services

## Security
We strive to make our application as close to HIPP compliant as possible. If you notice any security vulnerabilities, please feel free to reach out to blbergo@cpp.edu. Checkout our [security page](https://github.com/Mobility-Scooter-Project/mobility-scooter-web-backend/wiki/Security) to view specifics.