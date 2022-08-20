# Steps taken

- We continuously updated the steps taken in the Wiki

## Setup of Repository

 - We forked the project
 - We added contributors
 - We renamed main to trunk to indicate we will work with trunk-based development
 - We set up branch protection rules for the trunk branch
     - Require status checks to pass before merging
     - Require branches to be up to date before merging
     - Require conversation resolution before merging
     - Require linear history
     - Include administrators
 - Changed settings for PRS
     - Enabled issues on the repository
     - Restrict merging only to allow squash merging and rebase merging
     - Always suggest updating pull request branches
     - Automatically delete head branches
 - Created a Project with the Team Backlog template
     - Removed Backlog and Ready swimlane 
     - Configured Workflows so:
         - New issues are added to the backlog
         - Reopened issues are moved to In Progress
         - Closed issues are moved to Done
         - PRs with requested changes are moved to In Progress
         - Merged PRs are moved to Done
 - Clean up issue tags
 - Created Issues for all tasks with labels, the project, assignees, and the description. 

## 02 Run App

- On each machine we
    - Installed go with `sudo apt install golang` or `brew install go`.
    - Build the frontend and backend with `go build`.
    - Ran both the frontend and backend by running the compiled binary
    - Tried out the app.

## 03 Containers

- Added a Dockerfile to `frontend` to build an image `FROM golang:1.19-alpine`.
- Added a Dockerfile to `backend` to build an image `FROM golang:1.19-alpine`.
- Added a `docker-compose.yaml`.

## 03 Automation

- Added a new GitHub Action Workflow `test.yaml`.
- Updated the condition for running the action, so it runs whenever a new pull request is opened, reopened or edited.

## 03 Container Registry

- Added a new GitHub Action Workflow `deployment.yaml` that builds a docker image for all platforms and pushes it to GitHub Container Registry (we choose this instead of DockerHub to learn how to do it)
- Added labels to Dockerfiles to auto associate them with the repo they belong to.

## 03 CD

- Created three GitHub self-hosted runners:
    - One named development-runner with a custom label `development` (on inst58.z1)
    - One named staging-runner with a custom label `staging` (on inst41.z2)
    - One named production-runner with a custom label `production` (on inst42.z2)
- Made all GitHub self-hosted runners run as [services](https://docs.github.com/en/actions/hosting-your-own-runners/configuring-the-self-hosted-runner-application-as-a-service), such that they run in the background.
- Created the `ci/deployment.sh` script to run the `docker-compose.yaml` file with arguments that set the tags. The script is executed with self-hosted runners to deploy the cookie app on our dev (<http://inst58.z1.eficode.academy:8080>), staging (<http://inst41.z2.eficode.academy:8080>) and prod (<http://inst42.z2.eficode.academy:8080>) environments.
- To ensure that other users cannot run actions towards the repo, the self-hosted runner can be limited to run allowed actions within a GitHub owner's namespace.
    - We solved this by requiring approvals for forking the project. (forking the project is necessary for non-contributors to contribute)

## 04 Testing

- Created the `ci/health-check.sh` script to run a curl command to check if the service is up and running.
    - Ensured the script waits 5 seconds before testing to ensure the service is running.
- Updated the `deployment.yaml` pipeline to deploy as follows:
    - On pushes to trunk, deploy to the development environment.
    - On prereleases, deploy to the development environment, and if successful, deploy to the staging environment.
    - On releases, deploy to the development environment, and if successful, deploy to the staging environment, and after that, the production environment.
- Updated the `deployment.yaml` pipeline to run the health check after each successful deployment. Fail the pipeline if any check fails.

## 04 Container Orchestration and Database

- Added Redis to our `docker-compose.yaml` file.
- Generated manifest files from our `docker-compose.yaml` file with Kompose.
- The manifest files consist of:
    - Deployment files to deploy all required pods.
    - Service files to deploy the services that expose the applications internally and to the internet.
- Set the env variable `REDIS_DNS` to tell the backend what URL the Redis Server is exposed on.
- Updated the `deployment.yaml` pipeline to use `kubectl apply -f ./manifests/generated` to deploy the apps to Kubernetes instead of deploying to docker with the `ci/deploy.sh` script.
   - As part of this, we substitute the images tags with either trunk (for the development environment) or the version tag (for the staging and production environment)
- We updated the `health-check.sh` script to test the load balancer URLs spun up by the external AWS LoadBalancer.

> **Warning**
> We had a very mystical error with this one. If nothing else is set, the BACKEND_PORT is set to a default value of 9000 from the backend go app. Unfortunately, something sets the environment variable to `tcp://CLUSTER_IP:9000` in the container. This fucked up the app in a way where any request sent towards the backend would crash the frontend.

## Help to find the deployed apps URLs:

1. Go to the machine with a deployed app.
2. Run `kubectl get services`
3. Copy the `External IP` and use it like so in the browser: `http://{EXTERNAL_IP}/` (No need to set the port, as we mapped default HTTP port 80 to the containers port)