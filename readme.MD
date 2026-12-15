# Docker Best Practices

## 1. Use Official and Verified Images
- **Official Images:** Start with official images from Docker Hub when possible, as they are maintained and updated regularly.
- **Minimal Base Images:** Use minimal base images (like `alpine`) to reduce the attack surface and image size.

## 2. Keep Images Small
- **Multi-Stage Builds:** Use multi-stage builds to minimize the final image size by only including necessary components.
- **Remove Unnecessary Files:** Clean up package lists, cache files, and other unnecessary files to keep the image lean.

## 3. Tag Images Properly
- **Version Tagging:** Tag images with version numbers (e.g., `myapp:1.0`) instead of just using `latest` to avoid ambiguity and ensure consistency across deployments.

## 4. Manage Secrets Securely
- **Environment Variables:** Avoid hardcoding secrets in your Dockerfile or image. Use environment variables or Docker secrets for sensitive information.
- **Docker Secrets:** Utilize Docker Swarm or Kubernetes secrets management for secure storage and usage of sensitive data.

## 5. Use Dockerignore
- **.dockerignore File:** Include a `.dockerignore` file to prevent unnecessary files and directories from being added to the build context, speeding up the build process and keeping the image clean.

## 6. Run as Non-Root User
- **Non-Root User:** Create and run containers with a non-root user to improve security. You can add a user in the Dockerfile using `RUN useradd -m myuser` and switch to that user with `USER myuser`.

## 7. Optimize Layer Caching
- **Layer Order:** Order your Dockerfile instructions to maximize layer caching. Frequently changing commands should be at the end of the Dockerfile.
- **Combine Commands:** Combine commands where possible to reduce the number of layers, but balance it with readability.

## 8. Leverage Health Checks
- **Healthcheck:** Define `HEALTHCHECK` instructions in your Dockerfile to allow Docker to monitor the health of your application and take action if it becomes unhealthy.

## 9. Use Volumes for Persistent Data
- **Volumes:** Use Docker volumes to persist data outside of the container’s filesystem, ensuring data is not lost when the container is removed or updated.
- **Bind Mounts:** Use bind mounts for development to sync code changes in real-time.

## 10. Limit Container Resources
- **Resource Constraints:** Set resource limits (`--memory`, `--cpu-shares`, etc.) to prevent a single container from consuming excessive resources on the host.

## 11. Network Configuration
- **Custom Networks:** Use custom networks to isolate containers and manage communication more securely and efficiently.
- **Service Discovery:** Use Docker's built-in DNS service for container name resolution within custom networks.

## 12. Log Management
- **Log Drivers:** Configure appropriate log drivers (`json-file`, `syslog`, `fluentd`, etc.) to manage container logs effectively.
- **Centralized Logging:** Use centralized logging solutions to aggregate and analyze logs from multiple containers and hosts.

## 13. Security Best Practices
- **Minimal Privileges:** Grant the minimum necessary privileges to your containers.
- **Regular Updates:** Regularly update base images and dependencies to mitigate vulnerabilities.

## 14. Automated Builds and CI/CD Integration
- **CI/CD Pipelines:** Integrate Docker builds into your CI/CD pipelines to automate testing, building, and deployment of images.
- **Automated Tests:** Write and run automated tests to validate your Docker images before deploying them.

## 15. Documentation and Comments
- **Document Dockerfiles:** Comment and document your Dockerfiles to explain the purpose of each instruction, making it easier for others to understand and maintain.

By following these best practices, you can ensure that your Docker containers are secure, efficient, and maintainable.

## Expense-Docker-Project-Running-Commands.
# 1. We are using three Docker containers:

1.MySQL – Database layer.

2.Backend (Node.js) – Application/business logic layer.

3.Frontend (NGINX) – User interface layer.

2. Clone the GitHub repository

```
git clone https://github.com/HarshaCloud407/expense-docker-project.git
```
```
cd expense-docker-project
```
3. Build the MySQL Docker image

```
docker build -t hariprasad123456/mysql:4.0.0 .
```
```
cd ../backend
```
. Build the Backend Docker image
```
docker build -t hariprasad123456/backend:4.0.0 .
```
```
cd ../frontend
```
5. Build the Frontend Docker image
```
docker build -t hariprasad123456/frontend:4.0.0 .
```
6. Create a Docker network
```
docker network create expense
docker network ls
```
7. Run the MySQL container
```
docker run -d --name mysql --network expense hariprasad123456/mysql:4.0.0
```
8. Run the Backend container
```
docker run -d --name backend --network expense hariprasad123456/backend:4.0.0
```
9. Run the Frontend container
```
docker run -d --name frontend --network expense -p 80:8080 hariprasad123456/frontend:4.0.0
```
10. You can access your application using:
```
http://YOUR_SERVER_PUBLIC_IP
```
11. Enter Inside Container
```
docker exec -it mysql mysql -uroot -pExpenseApp@1
```
11. Check available databases
```
SHOW DATABASES;
```
12. Select the transactions database
```
USE transactions;
```
13. Display tables
```
SHOW TABLES;
```
14. Retrieve transaction records
```
SELECT * FROM transactions;
```

# Docker Volumes
1. Docker Volumes – Introduction
- Containers are ephemeral: Containers are temporary; when a container is removed, its internal data is lost.
- Data persistence: Docker volumes help preserve data even after containers are deleted.
- Volume mounting: Mounts storage from the host machine into the container.
- Mount syntax: host_path:container_path
# 2. Types of Docker Volumes
  1. Unnamed Volume: A volume created automatically by Docker without a user-defined name.
  2. Named Volume: A volume created with a specific name and managed by Docker.
 Creating Directory.
```
  mkdir nginx-data
```
Change Directory.
```
cd nginx-data
```
Runs an Nginx container in detached mode and mounts the host directory to the container's web root.
```
docker run -d -v /home/ubuntu/nginx-data:/usr/share/nginx/html -p 80:80 nginx
```
Opens an interactive Bash shell inside the running container.
```
docker exec -it container-id bash
```
Navigates to the Nginx HTML directory inside the container.
```
cd /usr/share/nginx/html
```
Creates an HTML file inside the container, which is also stored on the host because of the bind mount.
```
echo "<h1>this is from host storage</h1>" > hello.html
exit
```
Forcefully stops and removes the container without deleting the host-mounted data.
```
docker rm -f aefd
```
Creates a new Nginx container using the same host directory to access previously stored data.
```
docker run -d -v /home/ubuntu/nginx-data:/usr/share/nginx/html -p 80:80 nginx
```
Lists all currently running containers.
```
docker ps
```
Opens an interactive Bash shell inside the specified container.
```
Creates volume.html in the current host directory.
```
echo "<h1>this is from host storage</h1>" > volume.html
```
Opens an interactive Bash shell inside the specified container.
```
docker exec -it 3824 bash
```
Creates a named Docker volume called nginx-html.
```
docker volume create nginx-html
```
Lists all Docker volumes available on the host.
```
docker volume ls
```
Displays detailed information about the named Docker volume, including its mount point.
```
docker inspect nginx-html
```
Forcefully stops and removes the specified container.
```
docker rm -f 3824
```
Starts an Nginx container and mounts the named volume to the Nginx HTML directory.
```
docker run -d -v nginx-html:/usr/share/nginx/html -p 80:80 nginx
```
Displays running containers.
```
docker ps
```
Forcefully stops and removes the specified container while retaining the named volume.
```
docker rm -f container-id
```
Git repo code you have to clone.
```
git clone https://github.com/HarshaCloud407/expense-docker-project.git
```
change directory.
```
cd /expense-docker-project
```
Creates and starts all services defined in the Docker Compose file in detached mode.
```
docker compose up -d
```
Connects to the MySQL database inside the specified running container using the root username and password.
```
docker exec -it e7bf655 mysql -uroot -pExpenseApp@1
```
Displays all databases available in MySQL commands fallow one to one.
```
SHOW DATABASES;
USE transactions;
SHOW TABLES;
SELECT * FROM transactions;
```
Stops and removes Compose containers and networks; named volumes are retained by default unless -v is specified.
```
docker compose down
```
again starts all services defined in the Docker Compose file in detached mode.
```
docker compose up -d
```
Access application Insert data and check it.
```
http://Public-IP
```
