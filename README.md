# React CI/CD Pipeline with GitLab and AWS

This project demonstrates a complete CI/CD pipeline for deploying a React application using GitLab CI/CD and AWS services.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend application |
| GitLab CI/CD | Pipeline orchestration |
| Docker | Application containerization |
| AWS S3 | Staging website hosting |
| AWS Elastic Beanstalk | Production deployment |
| AWS EC2 & IAM | Infrastructure and access control |

## Pipeline Overview

### 1. Build Stage

- Install dependencies.
- Run linting and unit tests.
- Build the React application into the `build/` directory.

### 2. Package Stage

- Build a Docker image using `Dockerfile`.
- Push the image to the GitLab Container Registry.

### 3. Test Docker Image

- Start a container from the image.
- Verify that `/version.html` contains the correct build ID.

### 4. Deploy to Staging (S3)

- Sync the contents of `build/` to the S3 bucket `dulith-2025514-staging`.
- Access the staging application at:

  http://dulith-2025514-staging.s3-website-us-east-1.amazonaws.com

### 5. Test Staging

- Request `version.html` from the staging website.
- Verify that it contains the expected build ID.

### 6. Deploy to Production (Elastic Beanstalk)

- Manually trigger the deployment job in GitLab.
- Create a new application version using `Dockerrun.aws.json`.
- Update the Elastic Beanstalk environment.

Production URL

http://mywebsite-env.eba-ftsbgqfk.us-east-1.elasticbeanstalk.com

## Environment Variables

Configure the following variables in GitLab CI/CD Settings.

| Variable | Purpose |
|---|---|
| `CI_REGISTRY_USER` | GitLab registry username |
| `CI_REGISTRY_PASSWORD` | GitLab registry password |
| `GITLAB_DEPLOY_TOKEN` | Docker authentication in AWS |
| `AWS_ACCESS_KEY_ID` | AWS CLI access key |
| `AWS_SECRET_ACCESS_KEY` | AWS CLI secret key |
| `AWS_S3_BUCKET` | S3 bucket for production deployment |

## Key Files

| File | Purpose |
|---|---|
| `.gitlab-ci.yml` | Main CI/CD pipeline configuration |
| `Dockerfile` | Builds the Nginx and React image |
| `auth.json` | Docker registry authentication template |
| `Dockerrun.aws.json` | Elastic Beanstalk container definition |

## Manual Deployment to Production

1. Confirm that the staging application works.
2. Open the GitLab pipeline.
3. Click the **Play** button on the production deployment job.
4. Monitor the deployment logs.
5. Verify the application in Elastic Beanstalk.

## Notes

- Use the `us-east-1` AWS region for this project.
- Use IAM roles with the minimum required permissions.
- Ensure the S3 bucket exists before deployment.
- Ensure the Beanstalk environment name matches `Mywebsite-env`.

