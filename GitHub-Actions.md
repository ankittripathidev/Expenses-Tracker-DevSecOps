# 🚀 Expenses Tracker – Complete DevSecOps CI/CD Pipeline

**Repository:** [Expenses-Tracker-DevSecOps](https://github.com/ankittripathidev/Expenses-Tracker-DevSecOps)

**Technology Stack:** Java 25, Spring Boot, Maven, Thymeleaf, MySQL, Nginx and Docker.

---

# Step 1. Create AWS EC2 Instance

- Instance Name: `Expenses-Tracker-DevSecOps`
- OS: Ubuntu
- RAM: 4 GB minimum (8 GB recommended for running all services together)
- Architecture: x64

**Note:** Running the application, GitHub runner and SonarQube together can require more than 4 GB RAM. Monitor memory usage and resize the instance if necessary.

# Step 2. Install Docker & Docker Compose

```bash
sudo apt update -y
sudo apt upgrade -y

sudo apt install -y docker.io docker-compose-v2

sudo systemctl enable docker
sudo systemctl start docker

sudo usermod -aG docker ubuntu
newgrp docker

docker --version
docker compose version
docker ps
```

# Step 3. Configure Self-Hosted GitHub Actions Runner

Navigate to:

**GitHub Repository → Settings → Actions → Runners → New self-hosted runner**

Select:

- Runner Image: Linux
- Architecture: x64

### Create Runner Directory

```bash
mkdir actions-runner && cd actions-runner
```

Download and extract the runner package using the commands provided by GitHub.

### Configure Runner

```bash
./config.sh --url https://github.com/OWNER/REPOSITORY --token <REGISTRATION_TOKEN>
```

| Setting | Value |
|---|---|
| Runner Group | Default |
| Runner Name | `Expenses-Tracker-Runner` |
| Labels | Default |
| Work Folder | `ExpensesTracker-work` |

### Start Runner

For manual execution:

```bash
./run.sh
```

Recommended: Install it as a service.

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

Verify: **GitHub → Settings → Actions → Runners → Idle / Online**

---

# Step 4. SonarQube Community Server Setup

### Configure Linux Kernel Requirements

Before starting SonarQube, configure the required virtual memory setting on EC2:

```bash
sudo sysctl -w vm.max_map_count=524288
```

To persist the setting:

```bash
echo "vm.max_map_count=524288" | sudo tee /etc/sysctl.d/99-sonarqube.conf
sudo sysctl --system
```

### Run SonarQube on EC2

Use persistent Docker volumes to preserve SonarQube data, plugins and configuration.

```bash
docker run -d \
  --name SonarQube-Server \
  --restart always \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_logs:/opt/sonarqube/logs \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  sonarqube:community
```

### Access SonarQube

```text
http://<EC2_PUBLIC_IP>:9000
```

- Allow port `9000` in the EC2 Security Group.
- Default username: `admin`
- Default password: `admin`
- Change the default password after login.

**Important:** Do not store your actual SonarQube password in this documentation or GitHub.

### Generate SonarQube Token

Navigate to:

**Profile → My Account → Security → Generate Tokens**

Generate and copy the token.

### Configure GitHub Secrets and Variables

Navigate to:

**Repository → Settings → Secrets and variables → Actions**

**Repository Secrets:**

| Name | Value |
|---|---|
| `SONAR_TOKEN` | SonarQube authentication token |
| `DOCKERHUB_TOKEN` | Docker Hub Personal Access Token |

**Repository Variables:**

| Name | Value |
|---|---|
| `SONAR_HOST_URL` | `http://<EC2_PUBLIC_IP>:9000` |
| `EC2_HOST_URL` | `http://<EC2_PUBLIC_IP>` |
| `DOCKERHUB_USERNAME` | Your Docker Hub username |

---

# Step 5. Create GitHub Actions Workflows

Create the workflow directory:

```bash
mkdir -p .github/workflows
```

Create the following **eight reusable workflows**.

## Goal 1 – Code Quality & Maven Build

**File:** `code-quality-tests.yml`

**Tools: Spotless & Checkstyle**

- Checkout source code.
- Setup Java 25 using Temurin.
- Configure Maven dependency caching.
- Give executable permission to Maven Wrapper.
- Check code formatting using Spotless.
- Check Java code quality using Checkstyle.
- Build the application using Maven.

```yaml
name: Code-Quality-Tests

on:
  workflow_call:

jobs:
  code-quality-and-tests:
    name: Code Quality and Maven Build
    runs-on: ubuntu-latest

    steps:
      # CHECKOUT CODE
      - name: Checkout Code
        uses: actions/checkout@v7

      # JAVA SETUP
      - name: Setup Java (JDK 25)
        uses: actions/setup-java@v6
        with:
          java-version: "25"
          distribution: temurin
          cache: maven

      # MAVEN WRAPPER PERMISSION
      - name: Give Maven Wrapper Permission
        run: chmod +x mvnw

      # CODE FORMATTING - SPOTLESS
      - name: Check Code Formatting (Spotless)
        run: ./mvnw -B spotless:check

      # CODE QUALITY - CHECKSTYLE
      - name: Run Linter (Checkstyle)
        run: ./mvnw -B checkstyle:check

      # BUILD APPLICATION
      - name: Maven Build
        run: ./mvnw -B clean package -DskipTests
```

**Note:** `-DskipTests` skips test execution. This workflow builds and packages the application but does not run unit tests.

## Goal 2 – Secret Scanning

**File:** `secret-scanning.yml`

**Tool: Gitleaks**

- Checkout complete Git history.
- Scan commits for exposed secrets.
- Detect accidentally committed passwords, tokens and API keys.

```yaml
name: Secrets-Scanning

on:
  workflow_call:

jobs:
  scan-secrets:
    name: GitLeaks Secret Scanning
    runs-on: ubuntu-latest

    steps:
      # CHECKOUT FULL GIT HISTORY
      - name: Checkout Code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      # GITLEAKS SCANNER
      - name: GitLeaks Secrets Scanner
        uses: gitleaks/gitleaks-action@v3
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Goal 3 – SAST & Filesystem Vulnerability Scanning

**File:** `security-scan.yml`

**Tools: CodeQL & Trivy**

### SAST – CodeQL

- Analyze Java source code.
- Perform static application security analysis.
- Upload findings to GitHub Code Scanning.

### Filesystem Scan – Trivy

- Resolve Maven dependencies.
- Build the application.
- Scan project files and dependencies.
- Detect HIGH and CRITICAL vulnerabilities.
- Generate and upload a security report.

```yaml
name: Security-Scanning

on:
  workflow_call:

permissions:
  contents: read

jobs:
  # ==========================================
  # SAST - CODEQL
  # ==========================================
  codeql-scan:
    name: SAST - CodeQL
    runs-on: ubuntu-latest

    permissions:
      contents: read
      security-events: write

    steps:
      - name: Checkout Code
        uses: actions/checkout@v7

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v4
        with:
          languages: java
          build-mode: autobuild

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v4
        with:
          category: "/language:java"

  # ==========================================
  # FILESYSTEM SCAN - TRIVY
  # ==========================================
  trivy-fs:
    name: Trivy Vulnerability Scan
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Source Code
        uses: actions/checkout@v7

      - name: Setup Java (JDK 25)
        uses: actions/setup-java@v6
        with:
          java-version: "25"
          distribution: temurin
          cache: maven

      - name: Give Maven Wrapper Permission
        run: chmod +x mvnw

      - name: Resolve Maven Dependencies
        run: ./mvnw -B dependency:resolve

      - name: Build with Maven
        run: ./mvnw -B clean package -DskipTests

      - name: Trivy Filesystem Scan
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          version: "v0.77.0"
          scan-type: "fs"
          scan-ref: "."
          scanners: "vuln,misconfig"
          severity: "HIGH,CRITICAL"
          exit-code: "0"
          format: "table"
          output: "trivy-fs-report.txt"

      - name: Upload Trivy Report
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: trivy-filesystem-report
          path: trivy-fs-report.txt
          if-no-files-found: ignore
          retention-days: 5
```

**Note:** Trivy uses `exit-code: "0"` here, so findings are reported but do not fail the job.

## Goal 4 – MySQL + JUnit/Spring Boot Testing

**File:** `testing.yml`

**Tools: MySQL 8.0, JUnit 5 & Spring Boot Test**

- Start MySQL database using GitHub Actions service containers.
- Create the `expenses_tracker` database.
- Wait for MySQL health check.
- Setup Java 25 using Temurin.
- Run Maven JUnit and Spring Boot tests.
- Generate Surefire and Failsafe test reports.
- Upload test reports as GitHub Actions artifacts.

```yaml
# =============================================
# Goal (4) ━━━ MySQL + JUnit/Spring Boot Tests
# =============================================

name: Testing

on:
  workflow_call:

permissions:
  contents: read

jobs:
  testing:
    name: MySQL Integration and Unit Tests
    runs-on: ubuntu-latest

    # MYSQL DATABASE SERVICE
    services:
      mysql:
        image: mysql:8.0

        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: expenses_tracker

        ports:
          - 3306:3306

        # WAIT FOR MYSQL TO BECOME HEALTHY
        options: >-
          --health-cmd="mysqladmin ping -h 127.0.0.1 -uroot -proot"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=10

    steps:
      # CHECKOUT SOURCE CODE
      - name: Checkout Code
        uses: actions/checkout@v7

      # JAVA SETUP
      - name: Setup Java (JDK 25)
        uses: actions/setup-java@v6
        with:
          java-version: "25"
          distribution: temurin
          cache: maven

      # MAVEN WRAPPER PERMISSION
      - name: Give Maven Wrapper Permission
        run: chmod +x mvnw

      # RUN JUNIT AND SPRING BOOT TESTS
      - name: Run Maven Tests
        run: ./mvnw -B clean verify
        env:
          SPRING_DATASOURCE_URL: jdbc:mysql://127.0.0.1:3306/expenses_tracker
          SPRING_DATASOURCE_USERNAME: root
          SPRING_DATASOURCE_PASSWORD: root

      # UPLOAD TEST REPORTS
      - name: Upload Maven Test Reports
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: maven-test-reports
          path: |
            target/surefire-reports/
            target/failsafe-reports/
          if-no-files-found: ignore
          retention-days: 5
```

**Important:**

- `127.0.0.1:3306` is correct because the GitHub Actions job runs directly on the hosted runner.
- Make sure Spring Boot reads the supplied datasource environment variables.
- Surefire runs ordinary unit tests. Failsafe runs integration tests when its plugin and test naming conventions are configured.
- `mvn clean verify` executes the complete Maven verification lifecycle.

## Goal 5 – SonarQube Code Analysis

**File:** `sonarqube-scan.yml`

**Tool: SonarQube Maven Scanner**

- Connect to the SonarQube server.
- Authenticate using `SONAR_TOKEN`.
- Build and analyze the Java application.
- Report code quality issues, vulnerabilities, security hotspots and maintainability findings.

```yaml
name: SonarQube-Analysis

on:
  workflow_call:

jobs:
  sonarqube-scan:
    name: SonarQube Scanner
    runs-on: ubuntu-latest

    steps:
      # CHECKOUT CODE
      - name: Checkout Code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      # JAVA SETUP
      - name: Setup Java
        uses: actions/setup-java@v6
        with:
          java-version: "25"
          distribution: temurin
          cache: maven

      # MAVEN WRAPPER PERMISSION
      - name: Give Maven Wrapper Permission
        run: chmod +x mvnw

      # MAVEN BUILD AND SONARQUBE ANALYSIS
      - name: Maven Build and SonarQube Analysis
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ vars.SONAR_HOST_URL }}
        run: |
          ./mvnw -B clean verify -DskipTests \
            org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
            -Dsonar.host.url="$SONAR_HOST_URL"
```

**Note:** This workflow uses the Maven SonarQube Scanner plugin. The alternative `SonarSource/sonarqube-scan-action` method is not used here.

## Goal 6 – Docker Build, Security Scan & Push

**File:** `docker-build-push.yml`

**Tools: Hadolint, Docker Buildx & Trivy**

- Lint Dockerfile using Hadolint.
- Build the application Docker image.
- Scan the image using Trivy.
- Detect HIGH and CRITICAL vulnerabilities.
- Authenticate with Docker Hub.
- Push the image to Docker Hub.

```yaml
name: Docker-Build-Push

on:
  workflow_call:

jobs:
  build-scan-push:
    name: Docker Build, Scan and Push
    runs-on: ubuntu-latest

    steps:
      # CHECKOUT CODE
      - name: Checkout Code
        uses: actions/checkout@v7

      # DOCKERFILE LINTING
      - name: Lint Dockerfile
        uses: hadolint/hadolint-action@v3.5.0
        with:
          dockerfile: Dockerfile
          failure-threshold: warning

      # SETUP DOCKER BUILDX
      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v4

      # BUILD DOCKER IMAGE
      - name: Build Docker Image
        uses: docker/build-push-action@v7
        with:
          context: .
          load: true
          tags: ${{ vars.DOCKERHUB_USERNAME }}/expenses-tracker:latest

      # TRIVY IMAGE SCANNING
      - name: Scan Docker Image
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ${{ vars.DOCKERHUB_USERNAME }}/expenses-tracker:latest
          version: "v0.77.0"
          format: "table"
          exit-code: "1"
          ignore-unfixed: true
          vuln-type: "os,library"
          severity: "CRITICAL,HIGH"

      # DOCKER HUB LOGIN
      - name: Docker Hub Login
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      # PUSH DOCKER IMAGE
      - name: Push Docker Image
        run: docker push ${{ vars.DOCKERHUB_USERNAME }}/expenses-tracker:latest
```

**Published Image:**

```text
ankittripathidocker/expenses-tracker:latest
```

## Goal 7 – Continuous Deployment to AWS EC2

**File:** `deploy.yml`

**IMPORTANT: Runs on the self-hosted GitHub Actions runner installed on AWS EC2.**

Steps:

1. Checkout repository.
2. Authenticate with Docker Hub.
3. Pull the latest Docker image.
4. Deploy using Docker Compose.
5. Verify running containers.

```yaml
name: Deploy-EC2

on:
  workflow_call:

jobs:
  deploy:
    name: Continuous Deployment to EC2
    runs-on: self-hosted

    steps:
      # CHECKOUT SOURCE CODE
      - name: Checkout Code
        uses: actions/checkout@v7

      # DOCKER HUB LOGIN
      - name: Docker Hub Login
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      # PULL LATEST IMAGE
      - name: Pull Docker Image
        run: docker compose pull

      # DEPLOY APPLICATION
      - name: Deploy Application
        run: docker compose up -d

      # VERIFY DEPLOYMENT
      - name: Verify Deployment
        run: docker compose ps
```

**Important:**

- Keep the existing production `.env` file on EC2.
- Do not overwrite production credentials with `.env.example`.
- Ensure the Compose file references the correct Docker Hub image and environment variables.
- Ensure the Compose file and application configuration are available in the runner workspace.

## Goal 8 – DAST with OWASP ZAP

**File:** `dast-scan.yml`

**Tool: OWASP ZAP Baseline Scan**

- Wait for the application to become available.
- Scan the deployed application.
- Identify common web security issues.
- Generate and publish the DAST report.

```yaml
name: DAST-OWASP-ZAP-Scan

on:
  workflow_call:

jobs:
  dast-scan:
    name: OWASP ZAP DAST Scan
    runs-on: ubuntu-latest

    steps:
      # CHECKOUT CODE
      - name: Checkout Code
        uses: actions/checkout@v7

      # WAIT FOR APPLICATION
      - name: Wait for Application
        env:
          TARGET_URL: ${{ vars.EC2_HOST_URL }}
        run: |
          until curl -fsS "$TARGET_URL" -o /dev/null; do
            echo "Waiting for application..."
            sleep 5
          done

      # OWASP ZAP BASELINE SCAN
      - name: OWASP ZAP Baseline Scan
        uses: zaproxy/action-baseline@v0.15.0
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          target: ${{ vars.EC2_HOST_URL }}
          fail_action: false
          allow_issue_writing: false
          artifact_name: dast-scan-report
```

**Note:** ZAP runs on `ubuntu-latest`, not on the EC2 self-hosted runner. `fail_action: false` allows the pipeline to continue even when ZAP reports findings.

---

# Step 6. Main Workflow – Call All Reusable Workflows

**File:** `devSecOps.yml`

Pipeline trigger: Push to `main`.

```yaml
# ===========================================================================
# Expenses-Tracker-App ━━━ Complete DevSecOps CI/CD Pipeline
# ===========================================================================

name: DevSecOps-CI/CD-Pipeline

on:
  push:
    branches:
      - main

# GLOBAL PERMISSIONS
permissions:
  contents: read
  security-events: write

jobs:
  # ===============================
  # CI ━━━ (Continuous Integration)
  # ===============================

  # (1) CODE QUALITY TESTING
  code-quality-tests:
    name: Code Quality Testing
    uses: ./.github/workflows/code-quality-tests.yml

  # (2) SECRET SCANNING
  secret-scanning:
    name: Secret Scanning
    uses: ./.github/workflows/secret-scanning.yml

  # (3) SECURITY SCAN (SAST + TRIVY)
  security-scan:
    name: Security Scan Tests
    uses: ./.github/workflows/security-scan.yml

  # (4) JUNIT + SPRING BOOT TESTING
  testing:
    name: MySQL Integration and Unit Tests
    needs:
      - code-quality-tests
      - secret-scanning
      - security-scan
    uses: ./.github/workflows/testing.yml

  # (5) SONARQUBE ANALYSIS
  sonarqube-analysis:
    name: SonarQube Vulnerability Analysis
    needs:
      - testing
    uses: ./.github/workflows/sonarqube-scan.yml
    secrets: inherit

  # (6) DOCKER BUILD, SCAN & PUSH
  docker-build-push:
    name: Docker-Build, Security-Scan, Push-Docker-Images
    needs:
      - sonarqube-analysis
    uses: ./.github/workflows/docker-build-push.yml
    secrets: inherit

  # ================================
  # CD ━━━ (Continuous Deployment)
  # ================================

  # (7) DEPLOYMENT TO EC2
  deploy:
    name: Deploy to EC2
    needs:
      - docker-build-push
    uses: ./.github/workflows/deploy.yml
    secrets: inherit

  # (8) DAST-SCAN
  dast-scan:
    name: DAST - OWASP ZAP Scan
    needs:
      - deploy
    uses: ./.github/workflows/dast-scan.yml
    secrets: inherit
```

**Pipeline execution:**

- Goals 1–3 run in parallel.
- Goal 4 runs after Goals 1–3 succeed.
- Goal 5 runs after JUnit and Spring Boot tests succeed.
- Goal 6 runs after SonarQube analysis succeeds.
- Goal 7 deploys the Docker image to EC2.
- Goal 8 scans the deployed application.

---

# Step 7. GitHub Actions Secrets & Variables

Navigate to:

**Repository → Settings → Secrets and variables → Actions**

### Repository Secrets

| Name | Purpose |
|---|---|
| `DOCKERHUB_TOKEN` | Docker Hub authentication |
| `SONAR_TOKEN` | SonarQube authentication |

### Repository Variables

| Name | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `SONAR_HOST_URL` | SonarQube server URL |
| `EC2_HOST_URL` | Deployed application URL |

`GITHUB_TOKEN` is automatically provided by GitHub Actions.

### Generate Docker Hub Personal Access Token (PAT)

1. Open Docker Hub.
2. Navigate to **Profile → Account Settings**.
3. Select **Personal access tokens**.
4. Click **Generate new token**.
5. Enter a token description and select the required permissions.
6. Generate and copy the token.
7. Add it as `DOCKERHUB_TOKEN` under GitHub Repository Secrets.

**Important:** Save the token securely because it may not be visible again.

---

# Step 8. Environment Configuration

**File:** `.env.example`

Example MySQL environment configuration:

```env
# MySQL Database
MYSQL_ROOT_PASSWORD=CHANGE_ME
MYSQL_DATABASE=expenses_tracker
```

Create `.env` from the example when setting up the environment for the first time:

```bash
cp .env.example .env
```

**Security Notes:**

- Never commit production `.env` to GitHub.
- Add `.env` to `.gitignore`.
- Use strong database credentials.
- Keep production `.env` on EC2.
- Ensure the MySQL password in the application configuration matches the container's database credentials.
- Keep the JDBC URL pointed to the MySQL Compose service name, not `localhost`, when the Spring Boot application runs in a separate container.

Example JDBC URL for Docker Compose:

```properties
spring.datasource.url=jdbc:mysql://mysql:3306/expenses_tracker?useSSL=false&serverTimezone=UTC
```

The MySQL service name, database name and credentials must match your actual `docker-compose.yml` and Spring Boot configuration.

**Important:** The GitHub Actions MySQL service uses separate temporary test credentials. It does not use the production EC2 `.env` file.

---

# Step 9. CI/CD Pipeline Overview

### Continuous Integration (CI)

1. Code Quality – Spotless & Checkstyle
2. Secret Scanning – Gitleaks
3. SAST – CodeQL
4. Filesystem Vulnerability Scanning – Trivy
5. Unit & Integration Testing – JUnit 5 + Spring Boot + MySQL
6. Code Analysis – SonarQube

### Build and Deployment (CD)

1. Dockerfile Linting – Hadolint
2. Docker Image Build
3. Docker Image Security Scanning – Trivy
4. Push Image to Docker Hub
5. Deploy to AWS EC2
6. Docker Compose
7. DAST – OWASP ZAP

### Security Scanning Overview

| Stage | Tool | Purpose |
|---|---|---|
| Code Quality | Spotless, Checkstyle | Formatting and code quality |
| SAST | CodeQL | Static security analysis |
| Secrets | Gitleaks | Secret detection |
| Testing | JUnit 5, Spring Boot Test | Unit and integration testing |
| Database Testing | MySQL 8.0 | Database integration |
| Filesystem | Trivy | Dependency and misconfiguration scanning |
| Code Analysis | SonarQube | Code quality and security analysis |
| Dockerfile | Hadolint | Dockerfile linting |
| Container | Trivy | Image vulnerability scanning |
| DAST | OWASP ZAP | Runtime web security testing |

---

# Step 10. EC2 Restart – Important Checklist

**EC2 public IP may change after stopping and starting the instance.**

### Step 1 – Update GitHub Variables

Update the following variables if the public IP changes:

```text
EC2_HOST_URL
SONAR_HOST_URL
```

### Step 2 – Start GitHub Runner

Navigate to the runner directory:

```bash
cd ~/actions-runner
```

If installed as a service:

```bash
sudo ./svc.sh status
sudo ./svc.sh start
```

If running manually:

```bash
./run.sh
```

### Step 3 – Check SonarQube

```bash
docker ps -a
```

If stopped:

```bash
docker start SonarQube-Server
```

If deleted, recreate the container and restore its persistent data if configured.

If SonarQube is recreated without preserving its data, verify whether the project and token still exist. Generate a new token and update `SONAR_TOKEN` if necessary.

### Step 4 – Verify Application

```bash
docker ps -a
docker compose ps
```

If required:

```bash
docker compose up -d
```

### Important Reminders

- Update EC2 and SonarQube URLs after IP changes.
- Start the GitHub Actions runner.
- Verify SonarQube is running.
- Keep the existing production `.env`.
- Preserve MySQL data using a Docker volume.
- Prefer an Elastic IP to avoid changing public IPs.

---

**Final Workflow Directory Structure**

```text
.github/
└── workflows/
    ├── devSecOps.yml
    ├── code-quality-tests.yml
    ├── secret-scanning.yml
    ├── security-scan.yml
    ├── testing.yml
    ├── sonarqube-scan.yml
    ├── docker-build-push.yml
    ├── deploy.yml
    └── dast-scan.yml
```

**Total: 1 Main Workflow + 8 Reusable Workflows.**

---

# Project Objective

Build an automated DevSecOps CI/CD pipeline for a Java Spring Boot Expenses Tracker application using Maven, Thymeleaf, MySQL and Nginx, integrating code quality checks, JUnit testing, SAST, secret scanning, filesystem and container vulnerability scanning, SonarQube analysis, Docker image publishing, AWS EC2 deployment and OWASP ZAP DAST.

**Architecture:**

Developer → GitHub Actions → Code Quality & Security Scanning → MySQL + JUnit Testing → SonarQube → Docker Build & Scan → Docker Hub → AWS EC2 Deployment → OWASP ZAP DAST.

**Pipeline Diagram:**

![DevSecOps GitHub-Actions CI/CD Pipeline](screenshots/devsecops.png)