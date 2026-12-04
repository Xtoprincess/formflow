# FormFlow Incident Report

## 1. Symptom

During Phase 3 of my FormFlow project, the GitHub Actions deployment pipeline encountered a problem when pushing Docker images to Docker Hub. The image push did not complete successfully, preventing the pipeline from completing the deployment.

## 2. Investigation Trail

I investigated the failed pipeline through the GitHub Actions workflow. I also checked my Docker Hub configuration and the credentials stored in GitHub Actions secrets.

I discovered that the Docker Hub access token did not have the required permission to push images. I needed a token with both Read and Write permissions.

## 3. Root Cause

The problem was caused by insufficient permissions on the Docker Hub access token. The pipeline needed Write permission to upload the built Docker images, but the token did not provide the required access.

## 4. Fix

I created a new Docker Hub access token with Read and Write permissions and updated the `DOCKERHUB_TOKEN` secret in my GitHub repository.

I then reran the GitHub Actions workflow. The pipeline completed successfully, the Docker images were pushed to Docker Hub, and the application was deployed to my AWS EC2 virtual machine.

The original failed run screenshot was not retained, so I cannot include it as before-fix evidence. The successful pipeline and Docker Hub image tags provide evidence of the corrected result.

## 5. Design Reflection

This incident taught me that successful authentication does not always mean that an account or token has all the permissions required for an operation.

In future projects, I will check token permissions carefully and give automated workflows only the access they need. I will also keep screenshots of failed and successful pipeline runs so that troubleshooting evidence is available for documentation.
## Evidence

- **Screenshot 13 – Successful GitHub Actions deployment:** Shows that the corrected pipeline completed successfully.
- **Screenshot 19 – Docker Hub image tags:** Shows the successfully pushed FormFlow image tag `sha-687e2ea`.

![Screenshot 13](Screenshots/13-finished-sucessful-deployment-on-github.png.png)
![Screenshot 19](Screenshots/19-docker-hub-tags-showing-sha-687e2ea.png.png)