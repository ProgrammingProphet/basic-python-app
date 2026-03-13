# Learning Jenkins CI/CD 🚀

Welcome to your basic but important project for learning Jenkins CI/CD! This project is a simple Python backend application (using Flask) designed to demonstrate the full lifecycle of a basic CI/CD pipeline.

## Project Structure

- `app.py`: Contains our main application code. It serves a simple REST API.
- `test_app.py`: Contains unit tests written using `pytest`. Testing is a crucial part of CI.
- `requirements.txt`: Lists the Python dependencies required to run the app and its tests.
- `Dockerfile`: Instructions to package our app into an isolated, runnable environment (a Docker container).
- `Jenkinsfile`: **The most important file.** This is "Pipeline as Code". It tells Jenkins exactly what steps to execute.
- `docker-compose.yml`: Spins up a Jenkins instance locally with Docker capabilities.
- `Dockerfile.jenkins`: Custom Jenkins image that embeds the Docker CLI.

---

## Understanding the Jenkins Pipeline Steps

When you connect this project to Jenkins, Jenkins will read the `Jenkinsfile` and execute the following stages:

### 1. Checkout Stage

**What happens:** Jenkins pulls your latest code from your Git repository (e.g., GitHub, GitLab).
**Why it matters:** Ensures every build uses the most up-to-date code.

### 2. Install & Test Stage 🧪

**What happens:** Jenkins spins up a temporary Python environment, installs the dependencies (`pip install -r requirements.txt`), and runs our unit tests (`pytest test_app.py`).
**Why it matters:** This is Continuous Integration (CI). If code is broken, testing fails, and the pipeline stops immediately so bugs don't reach production.

### 3. Build Docker Image Stage 🏗️

**What happens:** If tests pass, Jenkins runs a command to build a Docker image using the `Dockerfile`.
**Why it matters:** This creates a standard, portable "package" containing our application and its environment. It guarantees that "it works on my machine" translates to "it works everywhere."

### 4. Deploy Stage 🚀

**What happens:** In our simulated stage, Jenkins prints the commands to run the newly built Docker container. In a real scenario, it would restart services or push to a container registry, then deploy to a server or Kubernetes cluster.
**Why it matters:** This is Continuous Deployment/Delivery (CD). It puts the tested code into the hands of users.

---

### Step 1: Start Jenkins Locally via Docker

Since you don't have Jenkins installed natively, we will run it via Docker simply by executing:

```bash
docker compose up -d
```

*Note: This might take a minute initially as it builds the custom Jenkins image with Docker integrated!*

Once the container is up and running, find your initial setup password by running:

```bash
docker exec jenkins-dev cat /var/jenkins_home/secrets/initialAdminPassword
```

### Step 2: Access Jenkins and Setup

1. Open your browser and go to `http://localhost:8080`.
2. Paste the setup password from the above step.
3. Choose "Install suggested plugins" and let the process complete.
4. Create your first admin user.
5. Make sure the **Docker Pipeline** plugin is installed (Check under Manage Jenkins -> Plugins).

### Step 3: Create the Pipeline

1. Click **"New Item"** in the Jenkins dashboard.
2. Enter a name (e.g., `basic-python-cicd`).
3. Select **"Pipeline"** and click OK.
4. Scroll down to the **Pipeline** section.
5. In the **Definition** dropdown, choose **"Pipeline script from SCM"**.
6. Select **Git** as the SCM, add the repository URL, and ensure the script path is `Jenkinsfile`.
7. Save the configuration and click **"Build Now"**.
8. Watch the stages execute visually! Check the "**Console Output**" for detailed logs of what happened under the hood.

Happy Automating! 🛠️


