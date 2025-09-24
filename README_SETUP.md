# Step-by-Step Guide for Assignment 2 (macOS with Docker Desktop)

> Deadline: 04 Oct 2025, 11:59 PM AWST

## 0) Prerequisites
- macOS (Ventura / Sonoma or newer works fine)
- [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop) installed and running  
  (check with `docker version` and `docker compose version`)
- Git installed (macOS already has it by default: run `git --version`)
- GitHub account
- Docker Hub account (for image push, optional)

---

## 1) Create your Repos
1. **Fork the sample app**:  
   Fork https://github.com/aws-samples/aws-elastic-beanstalk-express-js-sample  
   → This is your Node.js app repo.

2. **Create a new repo**:  
   Name it `Project2-Compose`  
   → This will hold `docker-compose.yml`, Jenkins Dockerfile, plugins, and config.

---

## 2) Run Jenkins + Docker-in-Docker (DinD)
```bash
git clone <YOUR Project2-Compose repo>
cd Project2-Compose
docker compose up -d --build
