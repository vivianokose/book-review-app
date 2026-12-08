# Three-Tier High-Availability AWS Web Platform (Book Review App)

A fault-tolerant, three-tier full-stack web platform architected and deployed on Amazon Web Services across two Availability Zones using custom VPC isolation, public and internal Application Load Balancers, Amazon RDS Multi-AZ with read-replica failover, and keyless administration via AWS Systems Manager (SSM).

---

## Problem Statement

Deploying a full-stack web application in production requires strict network segmentation between internet-facing entry points, application servers, and stateful databases while surviving Availability Zone failures and eliminating exposed SSH management ports (`port 22`).

**Goal:** Design and deploy a multi-AZ, three-tier AWS environment that enforces defense-in-depth subnet isolation, automated database failover, least-privilege Security Groups, and zero-SSH administrative access.

---

## AWS Architecture Overview

The platform is deployed across three isolated network tiers inside a custom VPC (`10.0.0.0/16`) spanning two Availability Zones (`us-east-1a` and `us-east-1b`):

> **Traffic Flow:** `Internet Users` -> `Public ALB (Web Subnet)` -> `Next.js + Nginx Web Tier` -> `Internal ALB` -> `Node.js + Express App Tier (Private Subnet)` -> `Amazon RDS MySQL Multi-AZ + Read Replica (Isolated DB Subnet)`

| Tier | Technology | AWS Placement |
|---|---|---|
| **Web (Presentation)** | Next.js + Nginx on Ubuntu | EC2 in Public Subnets + Public ALB |
| **App (Business Logic)** | Node.js + Express (`port 3001`) | EC2 in Private Subnets + Internal ALB |
| **Database** | MySQL on Amazon RDS | Isolated Private Subnets, Multi-AZ + Read Replica |

### VPC & Subnet Design

| Subnet | Type | Availability Zone | CIDR |
|---|---|---|---|
| Web Subnet 1 | Public | `us-east-1a` | `10.0.1.0/24` |
| Web Subnet 2 | Public | `us-east-1b` | `10.0.2.0/24` |
| App Subnet 1 | Private | `us-east-1a` | `10.0.3.0/24` |
| App Subnet 2 | Private | `us-east-1b` | `10.0.4.0/24` |
| DB Subnet 1 | Private | `us-east-1a` | `10.0.5.0/24` |
| DB Subnet 2 | Private | `us-east-1b` | `10.0.6.0/24` |

### Defense-in-Depth Security Group Rules

| Security Group | Inbound Port | Allowed Source |
|---|---|---|
| Public ALB SG | HTTP `80` / HTTPS `443` | `0.0.0.0/0` (Public Internet) |
| Web Tier SG | HTTP `80` | Public ALB SG only |
| Internal ALB SG | TCP `3001` | Web Tier SG only |
| App Tier SG | TCP `3001` | Internal ALB SG only |
| Database SG | TCP `3306` | App Tier SG only |

### Architecture Diagram
![architecture-diagram](./architecture/architecture-diagram.svg)

---

## Security & Reliability Decisions

* **Zero Public SSH Exposure (`AWS SSM Session Manager`):** Replaced traditional bastion hosts and closed inbound TCP port `22` across all Security Groups. Administrative shell access runs exclusively over AWS Systems Manager Session Manager with IAM role authentication.
* **Tier-to-Tier Chained Security Groups:** No compute or database instance accepts traffic directly from the public internet; each tier only accepts connections from the upstream load balancer or application Security Group.
* **High Availability & Read-Replica Failover:** Compute instances and load balancers span two Availability Zones (`us-east-1a` and `us-east-1b`), backed by Amazon RDS Multi-AZ synchronous replication and a dedicated Read Replica.
* **Container & Compose Portability:** Includes `Dockerfile` and `docker-compose.yml` configurations (`Docker_README.md`, `mysql_docker.md`) for consistent local parity and containerized deployment workflows.

---

## Application Features & Stack

### Application Capabilities
* **User Authentication:** Registration, password hashing (`bcrypt.js`), and stateless JWT session authentication.
* **Book Catalog & Reviews:** Public browsing of book metadata and ratings, with authenticated review submission and timestamped audit records.

### Technology Stack
* **Frontend:** [Next.js](https://nextjs.org/), Tailwind CSS, Axios, React Context API
* **Backend:** Node.js, Express.js, MySQL, Sequelize ORM, JWT, `bcrypt.js`
* **Cloud & Infrastructure:** Amazon VPC, EC2, Public & Internal ALB, Amazon RDS (MySQL Multi-AZ + Read Replica), IAM, AWS SSM Session Manager, Docker, Ansible

---

## Repository Structure

    book-review-app/
    ├── frontend/                  # Next.js frontend source code
    │   ├── src/
    │   │   ├── app/               # Home, /book/[id], /login, /register routes
    │   │   ├── components/        # Reusable UI components
    │   │   ├── context/           # React Context for auth state
    │   │   ├── services/          # Axios API client functions
    │   │   └── styles/            # Tailwind global styles
    │   ├── next.config.js
    │   └── package.json
    ├── backend/                   # Node.js / Express REST API
    │   ├── src/
    │   │   ├── config/            # Database configuration and Sequelize connection
    │   │   ├── models/            # Data models (User, Book, Review)
    │   │   ├── routes/            # Express route handlers
    │   │   ├── controllers/       # API business logic
    │   │   ├── middleware/        # JWT authentication middleware
    │   │   └── server.js          # Backend entry point
    │   └── package.json
    ├── ansible/                   # Configuration management playbooks
    ├── docs/                      # Step-by-step AWS infrastructure guides
    │   ├── 01-vpc-setup.md        # VPC, subnets, route tables, IGW, NAT
    │   ├── 02-security-groups.md  # Chained Security Group rules per tier
    │   ├── 03-rds-setup.md        # MySQL RDS, Multi-AZ, Read Replica
    │   ├── 04-app-tier.md         # Node.js backend EC2 deployment
    │   ├── 05-web-tier.md         # Next.js + Nginx EC2 deployment
    │   ├── 06-load-balancers.md   # Public ALB and Internal ALB setup
    │   └── 07-testing.md          # End-to-end verification steps
    ├── architecture/              # Architecture diagram SVG assets
    ├── screenshots/               # Deployment & health-check evidence
    ├── docker-compose.yml         # Multi-container local orchestration
    └── README.md                  # Project architecture overview

---

## Local Setup & AWS Deployment Walkthrough

### 1. Local Development
Setup instructions for running the frontend, backend, and containerized MySQL database locally are documented in:
* [`/frontend/README.md`](./frontend/README.md)
* [`/backend/README.md`](./backend/README.md)
* [`Docker_README.md`](./Docker_README.md)

### 2. AWS Deployment Guides
Follow the numbered guides in `/docs` to provision and verify each layer of the architecture:
1. [VPC & Subnet Setup](docs/01-vpc-setup.md)
2. [Chained Security Groups](docs/02-security-groups.md)
3. [RDS MySQL Multi-AZ & Read Replica Setup](docs/03-rds-setup.md)
4. [App Tier Deployment](docs/04-app-tier.md)
5. [Web Tier Deployment](docs/05-web-tier.md)
6. [Public & Internal Load Balancer Configuration](docs/06-load-balancers.md)
7. [End-to-End Testing & Verification](docs/07-testing.md)

---

## Deployment Evidence & Verification

Verification screenshots across all infrastructure tiers are stored in [`/screenshots`](./screenshots):
* Public and Internal Application Load Balancers with healthy target groups
* Private Web and App Tier EC2 instances accessible via AWS SSM Session Manager
* Amazon RDS primary instance and Read Replica replication status
* Live end-to-end Book Review application served through the Public ALB DNS

---

## Author

**Vivian Chiamaka Okose**, DevOps & Cloud Infrastructure Engineer

* **GitHub:** [github.com/vivianokose](https://github.com/vivianokose)
* **LinkedIn:** [linkedin.com/in/okosechiamaka](https://www.linkedin.com/in/okosechiamaka/)
* **Dev.to:** [dev.to/vivian_okose](https://dev.to/vivian_okose)
* **Hashnode:** [hashnode.com/@vivianokose](https://hashnode.com/@vivianokose)
