# Hi, I'm Roshan Dixit

Backend developer based in Delhi, India. I build APIs and server-side applications with
**Laravel** and **NestJS**, and I take them all the way to production with **Docker** and
**CI/CD**.

- 4+ years building Laravel applications and REST APIs for agency clients
- Event-driven microservices in NestJS and TypeScript, with a federated GraphQL API
- Comfortable with the parts around the code: containers, pipelines, deployments and servers
- Currently learning: self-hosted infrastructure and building apps on local LLMs (Ollama)

## Tech

**Backend:**
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white)

**DevOps:**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)

**Also worked with:** WordPress, Shopify, Python

## Professional work

### Video streaming platform: federated GraphQL microservices (client project, private)

Main contributor to an Nx monorepo of NestJS microservices behind an Apollo Federation
gateway, on PostgreSQL (TypeORM) and Google Cloud. What I built:

- **Event-driven workflows** over Google Cloud Pub/Sub: a transactional outbox, retries and
  dead-letter queues, for example a full account-deletion flow that fans out to every service
- **Third-party integrations with signed webhooks:** identity verification (KYC) with
  signature checks and a replay window, and a video-provider integration
- **Video processing:** clip download and storage in Cloud Storage through Cloud Tasks, and
  vertical clip export with the Google Transcoder API
- **Integration test suites** with Jest for onboarding, KYC and account deletion

## Projects

### [Authentication API](https://github.com/RoshanDiXit2317/authentication-api)

REST API in Laravel for registration, login, logout, forgot password and reset password,
using Sanctum token auth, form request validation, consistent JSON responses and email
notifications. Runs locally with Docker (PostgreSQL + Mailpit).

### Coming soon

- **Infra**: provisioning, reverse proxy and CI/CD pipelines for deploying my projects

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roshan-dixit)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:roshandixit2317@gmail.com)

Open to backend roles. Feel free to reach out.
