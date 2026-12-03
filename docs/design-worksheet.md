# Phase 0 Design Worksheet: FormFlow

## 1. What the brief is asking for

The FormFlow project requires me to build and deploy a three-tier application using Docker, Docker Compose, Docker Hub, GitHub Actions and a Linux virtual machine.

I understand that the project has four main requirements:

1. **Separate the application into three tiers:** The frontend, backend and database must run in separate containers. This makes the application easier to manage and maintain.
2. **Deploy new versions regularly:** I need a process that can build, test and deploy updated application versions without manually repeating every step.
3. **Identify the version running in production:** I must be able to know exactly which version is currently running on the virtual machine.
4. **Recover from failed deployments:** If a new version does not work correctly, I must be able to return to a previously working version without rebuilding the entire application.

The brief also requires me to use one production environment rather than maintaining a second full staging environment.

**My solution:** I will use Docker Compose to manage the three application containers, Docker Hub to store versioned images, and GitHub Actions to automate testing, image publishing and deployment to my Linux virtual machine. I will also use health checks, deployment history and rollback scripts to make deployments safer and easier to track.

## 2.1 Tier boundaries

I have divided FormFlow into three separate tiers.

### Architecture diagram

```text
                    INTERNET
                        |
                        |
                 PUBLIC PORT 80
                        |
                        v
                +---------------+
                |   FRONTEND    |
                |    TIER 1     |
                +---------------+
                        |
                  frontend_net
                        |
                        v
                +---------------+
                |    BACKEND    |
                |    TIER 2     |
                +---------------+
                        |
                   backend_net
                  (Internal only)
                        |
                        v
                +---------------+
                |   DATABASE    |
                |    TIER 3     |
                | PostgreSQL 16 |
                +---------------+
                        |
                        v
                  db_data volume
```

### Tier boundaries table

| Container | What is inside | Who can reach it | Why it is separate |
|---|---|---|---|
| Frontend | The website and user interface | Public users through port 80 | It handles what users see and interact with. |
| Backend | Application logic and API | Frontend through the internal Docker network | It processes requests and communicates with the database. |
| Database | PostgreSQL 16 | Backend through the internal Docker network | It stores application data and should not be exposed directly to the internet. |

### Network design

I use two Docker networks:

- **frontend_net:** Connects the frontend and backend.
- **backend_net:** Connects the backend and database. It is marked `internal: true` to isolate this network from external network access.

The backend connects to both networks because it needs to communicate with the frontend and database.

Only the frontend publishes a public port. The backend and database do not expose public host ports.

I also use a named Docker volume called `db_data` to preserve database data when containers are recreated.

Health checks help ensure that the database and backend are ready before dependent services start.

## 2.2 Versioning and tagging strategy

I will use version tags based on the Git commit SHA.

My image naming format will be:

```text
DOCKERHUB_USER/formflow-frontend:sha-xxxxxxx
DOCKERHUB_USER/formflow-backend:sha-xxxxxxx
```

For example:

```text
mydockerid/formflow-frontend:sha-a1b2c3d
mydockerid/formflow-backend:sha-a1b2c3d
```

Both images will use the same tag because they belong to the same application release.

### Tagging rules

1. Every release will have a unique tag based on its Git commit.
2. Both frontend and backend images will use the same version tag.
3. I will not use the `latest` tag because it does not clearly identify a specific release.
4. I will not reuse an existing version tag for a different build.
5. My local development environment will use `IMAGE_TAG=local-dev`, while production will use a commit-based tag.

### Release flow

My release process will follow these steps:

1. I make changes to the application code.
2. I push the changes to the main branch on GitHub.
3. GitHub Actions checks the required secrets and generates a commit-based version tag.
4. The pipeline builds the frontend and backend images.
5. It starts the application and runs its tests and smoke checks.
6. If the checks pass, the images are pushed to Docker Hub.
7. The deployment job connects to the Linux VM through SSH.
8. The VM pulls the new images and starts the updated containers.
9. Health checks confirm that the new version is working.

### How I will know which version is live

I will identify the production version using these methods:

- The application page footer.
- The backend `/api/version` endpoint.
- The image tag shown by `docker ps` on the VM.
- The deployment history log at `/opt/formflow/deploy-history.log`.

The deployment history records the action, version, result, user and workflow run information.

### Rollback strategy

I will use automatic and manual rollback methods.

**Automatic rollback:**

The `deploy.sh` script checks whether the new deployment becomes healthy. It checks `/api/health` and `/api/version`.

If the new version fails its health checks, the script attempts to restore the previous version saved in `previous_tag`.

**Manual rollback:**

I can use the rollback workflow in GitHub Actions:

1. Open the repository on GitHub.
2. Select Actions.
3. Select Rollback.
4. Click Run workflow.
5. Enter a specific version tag or leave the field empty to use the saved previous version.

The workflow connects to the VM, runs `rollback.sh`, checks which version is live and performs an external public check.

I can also run the rollback script directly on the VM:

```bash
./rollback.sh
```

To restore a specific version:

```bash
./rollback.sh sha-a1b2c3d
```

I will document the rollback I actually perform during the project, including the version before and after the rollback and the test results.

## 2.3 Secrets handling plan

I will protect passwords, access tokens and SSH credentials by keeping them out of application source code and committed files.

### Secrets and configuration table

| Secret or configuration | What uses it | Where it is stored |
|---|---|---|
| `DOCKERHUB_USERNAME` | Identifies my Docker Hub account for image publishing | GitHub Actions Secrets |
| `DOCKERHUB_TOKEN` | Allows GitHub Actions to authenticate with Docker Hub | GitHub Actions Secrets |
| `VM_HOST` | Provides the VM address for deployment | GitHub Actions Secrets |
| `VM_USER` | Identifies the SSH user used for deployment | GitHub Actions Secrets |
| `VM_SSH_PRIVATE_KEY` | Allows GitHub Actions to connect securely to the VM | GitHub Actions Secrets |
| `VM_HOST_FINGERPRINT` | Helps verify the identity of the VM during SSH setup | GitHub Actions Secrets |
| `DB_PASSWORD` | Authenticates the application with PostgreSQL | Local `.env`, GitHub Actions Secrets and VM `.env` |
| Docker Hub username (`DOCKERHUB_USER`) | Identifies the Docker Hub account used by Docker Compose | Local `.env` and VM `.env` |

### Where the environment files are kept

**On my computer:**

I use a local `.env` file for development settings such as the Docker Hub username, image tag and database credentials.

The `.env` file is excluded from Git using `.gitignore`. I will not commit it to GitHub.

**On GitHub:**

I will store the deployment credentials and other required values under the repository's Settings, Secrets and variables, Actions.

The workflow uses these seven secret names:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`
- `VM_HOST`
- `VM_USER`
- `VM_SSH_PRIVATE_KEY`
- `VM_HOST_FINGERPRINT`
- `DB_PASSWORD`

**On the virtual machine:**

The production environment file is stored at:

```text
/opt/formflow/.env
```

The `make-env.sh` script creates this file and sets its permissions to `600`. This restricts access to the file to its owner.

The deployment workflow does not copy my local `.env` file to the VM. The `env-sync.sh` script checks that the GitHub `DB_PASSWORD` matches the password already stored on the VM. It does not overwrite an existing environment file when the passwords do not match.

### Additional configuration that is not secret

Values such as `DB_NAME`, `DB_USER`, `IMAGE_TAG` and `HTTP_PORT` are configuration settings. They are not passwords or access tokens.

### My security rule

No secret will be hardcoded in my Dockerfiles, application source code or committed configuration files. I will keep sensitive credentials in environment files or GitHub Actions Secrets, protect the VM environment file and avoid exposing passwords in logs.

## Notes where the build differs from this worksheet

I will complete this section after implementing and testing the application.

I will record any differences between my original design and the final implementation, together with the reason for each change.

- No implementation differences have been confirmed yet.
