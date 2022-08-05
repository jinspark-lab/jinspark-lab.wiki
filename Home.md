Welcome to the jinspark-lab wiki!


# Description

Project jinspark-lab is for making useful portfolio for developers. 

Web service includes below functionalities.

1. Profile contains User Skill, Career and Project.

2. Executable User tools shared public. It is recommended to include System Design and Code repository.

3. Admin pages to manipulate content.

## Tech Stacks

### Main web service 

1. Language & Framework : Java 11+, Spring 5+, Guava, MyBatis, MySQL, ReactJS
2. Cloud : AWS
3. System : Docker, ECS(Orchestration)
4. VCS : Github (This repo!)

### Sub-projects

It depends on project itself. This could be implemented as MSA.

## High-level Architecture (Web service)

![Highlevel](https://d26rx9t37cawwe.cloudfront.net/service_arch_highlevel.png)

- Seperate Frontend stack from Backend (CSR). Frontend React App is provided by S3 + CloudFront(CDN)
- Backend application is built on Spring & Docker. Docker nodes are orchestrated through Amazon ECS and Application Load Balancer routes traffics to backend apps.
- Admin is also implemented inside Backend (Physically Same infrastructure)
- Database Layer uses MySQL as Main DB backend and Redis(ElastiCache) as Cache layer.

### Access Layer
![Access](https://d26rx9t37cawwe.cloudfront.net/accessflow.png)
- Frontend & Backend is behind CloudFront distribution. Backend path is mapped from /api path.
- Frontend URL : www.jinspark-lab.click/index.html
- Backend API URL : www.jinspark-lab.click/api

## DevOps Architecture

![DevOps](https://d26rx9t37cawwe.cloudfront.net/devops_infra_highlevel.png)

- Frontend and Backend projects are managed by individual DevOps Pipeline.
- Every DevOps pipeline uses Github repository as Source, CodeBuild as build machine.
- Main service environment uses ECS based Containerized deployment.



