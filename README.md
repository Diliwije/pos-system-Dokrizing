Here is a comprehensive, English-only **README.md** file tailored to your project's architecture and the specific technical challenges you solved during the process.

---

# Dockerized Full-Stack POS System

A modern, containerized Point of Sale (POS) application built with a robust full-stack architecture. This project demonstrates the integration of an Angular frontend and a Node.js backend, fully orchestrated using Docker and optimized for cloud database connectivity.

## Tech Stack

* **Frontend:** Angular 21 (Reactive Forms, SCSS, Modular Architecture)
* **Backend:** Node.js & Express.js (RESTful API Design)
* **Database:** MongoDB Atlas (Cloud-hosted NoSQL)
* **DevOps & Deployment:**
* **Docker:** Multi-stage builds for optimized image sizes.
* **Docker Compose:** Orchestration of multi-container services.
* **Nginx:** High-performance web server used for serving the Angular production build and handling SPA routing.



## 📁 Project Structure

* `/devops-pos-system`: Node.js backend source code and Docker configuration.
* `/pos-system-client`: Angular frontend source code and Docker configuration.
* `docker-compose.yml`: Orchestration file defining services, networks, and volumes.

## ⚙️ Key Technical Solutions

### 1. Persistent Development Workflow

Used **Docker Volumes** to enable hot-reloading. The local source code is mounted to the container's `/app` directory, allowing changes to reflect instantly without rebuilding the image.

### 2. Nginx SPA Routing Fix

Implemented a custom `nginx.conf` with `try_files $uri $uri/ /index.html;` to prevent **404 Not Found** errors when refreshing pages on specific Angular routes.

### 3. Production Optimization

* **Font Inlining:** Disabled font inlining in `angular.json` to ensure successful builds in restricted network environments (like Docker containers).
* **Build Budgets:** Adjusted Angular build budgets to accommodate custom SCSS styles and external libraries.

## 🛠️ Prerequisites

Ensure you have the following installed:

* [Docker](https://www.docker.com/get-started)
* [Docker Compose](https://docs.docker.com/compose/install/)

## 🏃 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd DevOps-POS

```

### 2. Configure MongoDB

Ensure your MongoDB Atlas connection string in the `docker-compose.yml` is correct and your IP address is whitelisted in the Atlas Network Access settings.

### 3. Build and Run

Execute the following command to build the images and start the containers:

```bash
docker-compose up --build

```

The application will be available at:

* **Frontend:** `http://localhost:4200`
* **Backend API:** `http://localhost:3000`

## 📦 Docker Hub Images

You can pull the pre-built images directly from Docker Hub:

* **Backend:** `docker pull dilshan2002/pos-backend:v1`
* **Frontend:** `docker pull dilshan2002/pos-frontend:v1`

## ✨ Features

* **User Management:** Secure Sign-up and Login functionality.
* **Product Catalog:** Comprehensive CRUD operations for inventory.
* **Customer & Order Tracking:** Real-time management of sales and client data.
* **Cloud Integration:** Fully connected to MongoDB Atlas for persistent storage.

---

**Developed by:** [Dewasirige Thimalka Dilshan Wijerathna]
**University:** [NSBM Green University]
