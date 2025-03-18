# Introduction
Welcome to the Mobility Scooter Web App (MSWA) wiki! Below is an overview of the project, its goals, and links to documentation.

## Overview
The Mobility Scooter Project (MSP) is an initiative led by Dr. Tingten Chen at Cal Poly Pomona that aims to use AI and machine learning to analyze mobility scooter pateint data and to build software that aids research and development related to mobility scooters. The MSWA is a subproject of this lab, and focuses on building a web application that can manage and make predictions on patients posture data, with a secondary function being to provide training to physical therapy students.

## Apps
The MSWA is divided into the following submodules found in this monorepo:
- Backend API, a [Hono.js](https://hono.dev/) API targeting Node.js 20
- Video Worker, a Python app that processes videos with [Yolo v11](https://github.com/ultralytics/ultralytics)
- Web, a Remix.js Web Application targeting Node.js 20

Each repo has a README that contains information on running and testing each application.

### Docker Compose
The root of this repo contains a [docker-compose](https://docs.docker.com/compose/) file that can be used to recreate our production environment locally. It is necessary to run for every repo. A couple common issues are described below:

- If you have postgres or another one of the services running outside of docker-compose, suspend it to prevent port conflicts
- If you cannot start the containers, run `docker-compose down`
- If the issue presists, run `docker-compose down -v` **This will delete all volumes, you will have to reseed your database after this**
