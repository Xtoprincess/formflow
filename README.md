# FormFlow — Dockerized 3-Tier Application with CI/CD

## 1. Project Overview

FormFlow is a Dockerized three-tier web application that allows users to submit messages through a web form. The application uses a frontend, backend API and PostgreSQL database.

The project demonstrates containerization, Docker Compose, Docker Hub image management, automated testing and deployment using GitHub Actions, and deployment to an AWS EC2 Ubuntu virtual machine.

The application is deployed using a CI/CD pipeline that builds, tests, pushes and deploys versioned Docker images.

## 2. Architecture

The application contains three tiers:

1. **Frontend:** Provides the web interface used by visitors.
2. **Backend:** Handles application requests and communicates with the database.
3. **Database:** PostgreSQL stores submitted messages.

The frontend and backend communicate through the frontend network. The backend communicates with PostgreSQL through the backend network.

Only HTTP port 80 is publicly exposed. The backend and database ports are not directly exposed to the public internet.

### Architecture diagram

![FormFlow architecture](docs/architecture.png)

## 3. Technology Stack

- Docker
- Docker Compose
- Docker Hub
- GitHub Actions
- AWS EC2
- Ubuntu Linux
- PostgreSQL 16
- Nginx
- Git and GitHub
- Bash scripts

## 4. Repository Structure
formflow/
├── .github/
│   ├── scripts/
│   └── workflows/
│       ├── ci-cd.yml
│       └── rollback.yml
├── backend/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── deploy/
│   ├── deploy.sh
│   ├── rollback.sh
│   ├── make-env.sh
│   └── env-sync.sh
├── docs/
│   ├── Screenshots/
│   ├── architecture.png
│   ├── design-worksheet.md
│   ├── incident-report.md
│   └── incident-report.pdf
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── infra/
├── .env.example
├── .gitignore
├── docker-compose.yml
├── docker-compose.prod.yml
└── README.md



## 5. Running the Application Locally

### Requirements

Install the following before running the application:

- Git
- Docker Desktop
- Docker Compose

### Clone the repository

```bash
git clone https://github.com/Xtoprincess/formflow.git
cd formflow
```

### Configure environment variables

Create a `.env` file in the project root using the required application settings.

The configuration includes:

- `IMAGE_TAG`
- `DOCKERHUB_USER`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `HTTP_PORT`

Use your own secure database password. Do not commit `.env` to GitHub.

### Start the application

```bash
docker compose up --build -d
```

### Check the containers

```bash
docker compose ps
```

### Check application health

```bash
curl http://localhost/api/health
```

A successful response reports the database status, application status and running version.

### Stop the application

```bash
docker compose down
```

## 6. Dockerfiles Explained

FormFlow uses two separate Dockerfiles to build the frontend and backend images. Each Dockerfile defines the environment and instructions required to package its respective application component.

PostgreSQL uses the official PostgreSQL Docker image and is configured through Docker Compose. It does not require a custom Dockerfile in this project.

### Backend Dockerfile

Location: `backend/Dockerfile`

The backend is built using Python 3.12 slim because the application is written in Python and uses Flask.

```dockerfile
FROM python:3.12-slim

ARG APP_VERSION=unknown
ENV APP_VERSION=${APP_VERSION} \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--preload", "app:app"]
```

**Explanation of the instructions**

| Instruction | Purpose |
|---|---|
| `FROM python:3.12-slim` | Selects the lightweight Python 3.12 base image. |
| `ARG APP_VERSION=unknown` | Defines a build-time variable for the application version. |
| `ENV APP_VERSION=${APP_VERSION}` | Makes the application version available inside the container. |
| `PYTHONDONTWRITEBYTECODE=1` | Prevents Python from generating bytecode files. |
| `PYTHONUNBUFFERED=1` | Allows Python output to appear immediately in container logs. |
| `WORKDIR /app` | Sets `/app` as the working directory. |
| `COPY requirements.txt .` | Copies the dependency list into the image. |
| `RUN pip install --no-cache-dir -r requirements.txt` | Installs the Python packages required by the backend. |
| `COPY app.py .` | Copies the Flask application code into the image. |
| `RUN useradd --create-home appuser` | Creates a separate Linux user for running the application. |
| `USER appuser` | Runs the application as the non-root user instead of root. |
| `EXPOSE 5000` | Documents the port used by the backend application. |
| `CMD [...]` | Starts the Flask application using Gunicorn. |

**How the Gunicorn command works**

The final instruction starts the backend application.

- `gunicorn` starts the application server.
- `--bind 0.0.0.0:5000` makes the server listen on port 5000 on all container network interfaces.
- `--workers 2` starts two worker processes.
- `--preload` loads the application before the worker processes are created.
- `app:app` identifies the Flask application object named `app` inside `app.py`.

### Frontend Dockerfile

Location: `frontend/Dockerfile`

The frontend uses Nginx to serve the application's HTML page.

```dockerfile
FROM nginx:1.27-alpine

ARG APP_VERSION=unknown

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
RUN echo "${APP_VERSION}" > /usr/share/nginx/html/version.txt

EXPOSE 80
```

**Explanation of the instructions**

| Instruction | Purpose |
|---|---|
| `FROM nginx:1.27-alpine` | Uses the lightweight Nginx Alpine image as the base image. |
| `ARG APP_VERSION=unknown` | Defines a build-time application version variable. |
| `COPY nginx.conf /etc/nginx/conf.d/default.conf` | Copies the custom Nginx configuration into its configuration directory. |
| `COPY index.html /usr/share/nginx/html/index.html` | Copies the frontend webpage into the directory served by Nginx. |
| `RUN echo "${APP_VERSION}" > /usr/share/nginx/html/version.txt` | Creates a file containing the application version. |
| `EXPOSE 80` | Documents the port used by Nginx to serve the frontend. |

### Why Two Dockerfiles Are Used

The frontend and backend perform different functions and require different runtime environments.

The backend uses Python and Gunicorn to process application requests, while the frontend uses Nginx to serve the webpage.

Building them separately allows each component to have its own image, configuration and dependencies. This also makes it possible to build, version and deploy the two components independently.


## 7. Docker Images and Versioning

The frontend and backend are built as separate Docker images and published to Docker Hub.

Docker Hub account:

`endysamson`

Images are tagged using the first seven characters of the Git commit SHA.

Example:

```text
sha-687e2ea
```

This approach makes each deployment identifiable and allows a previous version to be restored.

The PostgreSQL image uses:

```text
postgres:16-alpine
```
## 8. Docker Compose Configuration

FormFlow uses Docker Compose to manage its three application services: frontend, backend and PostgreSQL database.

Docker Compose allows these services to run together while defining their configuration, networking, environment variables, persistent storage and health checks.

The project contains two Docker Compose configuration files.

###  Local Development Configuration

File location: `docker-compose.yml`

This file is used to build and run the application during local development.

It defines three services:

**Database service (`db`)**

- Uses the official `postgres:16-alpine` Docker image.
- Reads the database name, username and password from environment variables.
- Uses a named volume called `db_data` to preserve database information.
- Connects to the `backend_net` network.
- Includes a health check using `pg_isready` to confirm that PostgreSQL is ready to accept connections.

**Backend service (`backend`)**

- Builds the backend image using the Dockerfile in the `backend` directory.
- Uses the Docker Hub image name and image tag specified through environment variables.
- Receives the application version through the `APP_VERSION` build argument.
- Receives database connection details through environment variables.
- Uses `DB_HOST: db` to connect to the database using its Docker Compose service name.
- Waits for the database health check to pass before starting.
- Connects to both `frontend_net` and `backend_net`.
- Includes a health check that sends a request to the backend health endpoint.

**Frontend service (`frontend`)**

- Builds the frontend image using the Dockerfile in the `frontend` directory.
- Uses Nginx to serve the application webpage.
- Receives the application version through the `APP_VERSION` build argument.
- Maps the host HTTP port to container port 80.
- Waits for the backend health check to pass.
- Connects to `frontend_net`.

The frontend is the only service with a publicly published port. The backend and database are not directly exposed to the host through port mappings.

###  Production Configuration

File location: `docker-compose.prod.yml`

This file is used when deploying FormFlow to the AWS EC2 virtual machine.

Unlike the local configuration, the production Compose file pulls already-built frontend and backend images from Docker Hub instead of building them on the server.

The production configuration:

- Uses the official PostgreSQL image for the database.
- Pulls the backend image using the configured Docker Hub username and image tag.
- Pulls the frontend image using the configured Docker Hub username and image tag.
- Reads database credentials and other configuration from environment variables.
- Uses Docker networks to control communication between services.
- Uses health checks to verify that the database and backend are ready.
- Publishes the frontend through the configured HTTP port.

This approach allows the deployment server to run previously built and tested images rather than rebuilding the application during deployment.

###  Docker Networking

FormFlow uses two Docker networks:

**frontend_net**

Connects the frontend and backend services, allowing communication between the user-facing application and the backend API.

**backend_net**

Connects the backend and database services.

This network is configured with `internal: true`, restricting external connectivity through that network.

The database does not need to be directly accessible from the internet. The backend communicates with it internally using the service name `db`.

### Persistent Database Storage

The Compose files define a named volume called `db_data`.

It is mounted at:

`/var/lib/postgresql/data`

This is the directory where PostgreSQL stores its database files.

Using a named volume helps preserve database information when containers are stopped, removed or recreated.

###  Health Checks and Service Dependencies

Health checks help Docker determine whether important services are ready.

The database health check uses `pg_isready` to verify that PostgreSQL is accepting connections.

The backend health check sends a request to:

`http://localhost:5000/api/health`

The frontend is configured to wait until the backend is healthy before starting.

The backend similarly waits for the database health check to pass.

These dependencies help control the service startup order and reduce the chance of an application component starting before its required service is ready.

###  Difference Between Local and Production Compose Files

| Feature | Local Development | Production |
|---|---|---|
| Configuration file | docker-compose.yml | docker-compose.prod.yml |
| Frontend image | Built locally | Pulled from Docker Hub |
| Backend image | Built locally | Pulled from Docker Hub |
| Database image | PostgreSQL 16 Alpine | PostgreSQL 16 Alpine |
| Application version | Supplied through build arguments and image tags | Supplied through image tags |
| Deployment environment | Developer's computer | AWS EC2 virtual machine |

Both configurations manage the same three application tiers, but they serve different purposes. The local configuration supports development and image building, while the production configuration runs the published images on the EC2 server.


## 9. CI/CD PIPELINE
The CI/CD pipeline is implemented with GitHub Actions.

Workflow file:

`.github/workflows/ci-cd.yml`

The pipeline runs automatically when code is pushed to the `main` branch. It can also be started manually.

### Build and test stage

The pipeline:

1. Checks out the repository.
2. Checks that the required GitHub secrets exist.
3. Generates a commit-based image tag.
4. Logs in to Docker Hub.
5. Builds the frontend and backend images.
6. Starts a temporary application environment.
7. Runs smoke tests.
8. Removes the temporary test environment.
9. Pushes the images to Docker Hub after successful testing.

### Deployment stage

After the build and test job succeeds, the deployment job:

1. Establishes a secure SSH connection to the AWS EC2 virtual machine.
2. Copies the production deployment files.
3. Synchronises the database password.
4. Deploys the new version.
5. Checks the application through its public HTTP address.
6. Records deployment history.

If the public check fails, the workflow attempts to restore the previous working version.

## 10. AWS Deployment

The application is deployed to an Ubuntu virtual machine on AWS EC2.

The deployment uses Docker and Docker Compose on the VM.

The production deployment files are stored in the following directory on the EC2 virtual machine:

`/opt/formflow`

The screenshot below shows the FormFlow virtual machine in the AWS EC2 console. It provides evidence of the cloud infrastructure used to host the application.

![AWS EC2 Instance Running](docs/Screenshots/27-aws-ec2-instance-running.png)

`/opt/formflow`

The deployment configuration includes:

- `docker-compose.prod.yml`
- `deploy.sh`
- `rollback.sh`
- `make-env.sh`
- `env-sync.sh`

The production `.env` file stays on the VM and is not copied into the GitHub repository.

The public application is accessed through HTTP port 80.

## 11. Secrets and Configuration

Sensitive values are stored as GitHub Actions repository secrets and are never written directly into the workflow files.

The seven GitHub secrets used by this project are:

| Secret name | Purpose |
|---|---|
| `DB_PASSWORD` | Database password |
| `DOCKERHUB_TOKEN` | Docker Hub authentication |
| `DOCKERHUB_USERNAME` | Docker Hub account |
| `VM_HOST` | AWS VM address |
| `VM_HOST_FINGERPRINT` | SSH host verification |
| `VM_SSH_PRIVATE_KEY` | SSH authentication |
| `VM_USER` | VM login username |

Secret values must never be included in screenshots, documentation or source control.

## 12. Rollback and Recovery

The project supports automatic and manual rollback.

### Automatic rollback

If the deployment's public health check fails, the pipeline attempts to restore the previous working version.

The deployment scripts also maintain deployment history.

### Manual rollback

The manual rollback workflow is:

`GitHub → Actions → Rollback → Run workflow`

A specific version tag can be entered, for example:

```text
sha-6e1f13c
```

If the tag field is left empty, the VM uses the previously saved version.

The rollback workflow checks the live version and verifies the public application after the rollback.

## 13. Clean Clone Test

A clean-clone test was performed to confirm that the repository could be cloned into a fresh folder and run independently.

The test included:

- Cloning the GitHub repository into a separate folder.
- Configuring the environment file.
- Building and starting the application.
- Checking all three containers.
- Testing the health endpoint.
- Confirming that the database was available.

The test returned a successful health response:

```json
{
  "database": "up",
  "status": "ok",
  "version": "local-dev"
}
```

The temporary containers and test folder were removed after verification.

## 14. Challenges and Solutions

One challenge encountered during the project was a Docker Hub authentication issue caused by an access token without the required write permission.

The issue was resolved by using a Docker Hub token with the correct Read & Write permissions and updating the corresponding GitHub secret.

The pipeline was then rerun successfully, and the Docker images were pushed and deployed.

Another adaptation was using AWS EC2 instead of Azure for virtual machine deployment. This allowed the project to retain its Docker and GitHub Actions deployment approach while using the available cloud account.

## 15. Cleanup and Cost Considerations

The project uses AWS EC2 and Docker Hub.

To avoid unnecessary cloud charges, the EC2 instance should be stopped or terminated when it is no longer required. Note that stopping an instance does not necessarily remove all associated storage charges.

Local Docker resources can be stopped using:

```bash
docker compose down
```

Do not remove production data volumes unless the data is no longer needed.

## 16. Screenshots and Evidence

The following screenshots document the project setup, application, Docker images, deployment pipeline, rollback and clean-clone test.

### Initial setup and local application

1. `01-vscode-open.png.png` — FormFlow project open in Visual Studio Code.
2. `02-formflow-successful-submsission.png.png` — Successful form submission.
3. `03-health-version-network-checks.png.png` — Application health, version and network checks.
4. `04-git-status.png.png` — Git repository status.
5. `05-docker-build-push.png.png` — Docker image build and push.
6. `06-backend-tags-tab.png.png` — Backend Docker Hub tags.
7. `07-frontend-tags-tab.png.png` — Frontend Docker Hub tags.
8. `08-terminal-docker-images-with-no-tags.png.png` — Docker images before version tagging.
9. `09-terminal-with-the-three-container-running.png.png` — Three application containers running.
10. `10-formfow-with-public-IP-sha-6e1f13c.png.png` — Application accessed through the public IP.

### Infrastructure and CI/CD

11. `11-Port 5000-5432- timeout.png.png` — Backend and database ports are not publicly accessible.
12. `12-docker-port-mappings-showing-only-port-80-publicly-exposed.png.png` — Only HTTP port 80 is publicly exposed.
13. `13-finished-sucessful-deployment-on-github.png.png` — Successful GitHub Actions deployment.
14. `14-secret-kets-on-github.png.png` — GitHub repository secrets configuration.
15. `15-expanded-smoke-test.png.png` — Successful smoke test.
16. `16-expanded-public-test.png.png` — Successful public deployment check.
17. `17-phase3-updated-version-live.png.png` — Updated application version running live.
18. `18-terminal-deployment-history.png (2).png` — Deployment history on the VM.
19. `19-docker-hub-tags-showing-sha-687e2ea.png.png` — Docker Hub images with the new version tag.

### Rollback and final verification

20. `20-previous_tag.png.png` — Previously deployed version tag.
21. `21-website footer.png.png` — Application footer showing the deployed version.
22. `22-rollback-workflow-success.png.png` — Successful manual rollback workflow.
23. `23-rollback-history-proof.png.png` — Rollback recorded in deployment history.
24. `24-website-footer.png` — Website footer after rollback.
25. `25-number-of-screenshots-in-vscode.png.png` — Screenshot evidence folder in Visual Studio Code.
26. `26-clean-clone-test-success.png.png` — Successful clean-clone test with container and health-check results.
27. `27-aws-ec2-instance-running.png` — AWS EC2 instance used to host FormFlow.

## 17. Where to Find Each Required Item

| Required item | Location |
|---|---|
| Project documentation and deployment instructions | `README.md` |
| Architecture diagram | `docs/architecture.png` |
| Screenshots and evidence | `docs/Screenshots/` |
| Frontend Dockerfile | `frontend/Dockerfile` |
| Backend Dockerfile | `backend/Dockerfile` |
| Docker Compose configuration | `docker-compose.yml` |
| Production Compose configuration | `docker-compose.prod.yml` |
| CI/CD workflow | `.github/workflows/ci-cd.yml` |
| Rollback workflow | `.github/workflows/rollback.yml` |
| Completed design worksheet | `docs/design-worksheet.md` |
| Incident report | `docs/incident-report.pdf` |
| Successful deployment and rollback proof | `docs/Screenshots/` |
| Public access and port proof | `docs/Screenshots/` |
| Clean-clone test proof | `docs/Screenshots/26-clean-clone-test-success.png.png` |
| Complete source code | GitHub repository |

## 18. GitHub Repository

Project repository:

https://github.com/Xtoprincess/formflow

The repository contains the application source code, Docker configuration, deployment scripts, GitHub Actions workflows and project documentation.

## 19. Conclusion

FormFlow demonstrates how a three-tier application can be containerized, tested, versioned and deployed through an automated CI/CD pipeline.

The project also demonstrates secure secret handling, AWS virtual machine deployment, health verification, deployment history, rollback and clean-clone testing.