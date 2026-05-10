<h1>Dockerized Full-Stack POS System</h1>
A modern, containerized Point of Sale (POS) application built with a robust full-stack architecture. This project demonstrates the integration of an Angular frontend and a Node.js backend, fully orchestrated using Docker and optimized for cloud database connectivity.

<h2>Tech Stack</h2>
Frontend: Angular 21 (Reactive Forms, SCSS, Modular Architecture)

Backend: Node.js & Express.js (RESTful API Design)

Database: MongoDB Atlas (Cloud-hosted NoSQL)

DevOps & Deployment:

Docker: Multi-stage builds for optimized image sizes.

Docker Compose: Orchestration of multi-container services.

Nginx: High-performance web server used for serving the Angular production build and handling SPA routing.


<h2>📁 Project Structure</h2>
/devops-pos-system: Node.js backend source code and Docker configuration.

/pos-system-client: Angular frontend source code and Docker configuration.

docker-compose.yml: Orchestration file defining services, networks, and volumes.

⚙️ Key Technical Solutions
1. Persistent Development Workflow
Used Docker Volumes to enable hot-reloading. The local source code is mounted to the container's /app directory, allowing changes to reflect instantly without rebuilding the image.

2. Nginx SPA Routing Fix
Implemented a custom nginx.conf with try_files $uri $uri/ /index.html; to prevent 404 Not Found errors when refreshing pages on specific Angular routes.

3. Production Optimization
Font Inlining: Disabled font inlining in angular.json to ensure successful builds in restricted network environments (like Docker containers).

Build Budgets: Adjusted Angular build budgets to accommodate custom SCSS styles and external libraries.

🛠️ Prerequisites
Ensure you have the following installed:

Docker

Docker Compose
