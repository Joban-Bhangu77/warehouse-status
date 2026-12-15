<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:2563EB,100:06B6D4&height=230&section=header&text=Warehouse%20Status%20API&fontSize=42&fontColor=FFFFFF&animation=fadeIn&fontAlignY=35&desc=Production-Inspired%20Jenkins%20CI%20Pipeline&descAlignY=58" width="100%"/>

# 📦 Warehouse Status API

### Production-Inspired Continuous Integration Pipeline

**Infrastructure Automation • Pipeline as Code • Automated Testing • Software Reliability**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Groovy](https://img.shields.io/badge/Groovy-4298B8?style=for-the-badge&logo=apachegroovy&logoColor=white)

*Automate the Build. Validate the Quality. Deliver with Confidence.*

[Overview](#-project-overview) • [Architecture](#-system-architecture) • [Implementation](#-implementation-journey) • [Results](#-release-validation) • [Conclusion](#-conclusion)

[![Medium](https://img.shields.io/badge/Medium-Complete%20Practical%20Walkthrough-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@jobanjitsinghamritsar/building-a-production-inspired-jenkins-ci-pipeline-from-automated-testing-to-release-recovery-af11a6b98d61)

</div>

---

## 🌐 Project Overview

This project demonstrates the design and implementation of a production-inspired Continuous Integration (CI) pipeline for a Python-based Warehouse Status API.

The solution integrates Jenkins, Docker, GitHub, Flask, and Pytest to automate source code integration, dependency installation, application testing, quality validation, and release artifact generation.

Beyond successful pipeline execution, this project explores real-world engineering challenges, including distributed build architecture, infrastructure troubleshooting, intentional application failures, and controlled recovery.

> A reliable CI pipeline should not only build software successfully — it should prevent defective software from progressing toward release.

---

## 📖 Complete Practical Implementation

<div align="center">

### Building a Production-Inspired Jenkins CI Pipeline: From Automated Testing to Release Recovery

![Guide](https://img.shields.io/badge/Technical%20Guide-Step%20by%20Step-2563EB?style=flat-square)
![Practical](https://img.shields.io/badge/Implementation-Hands--on-16A34A?style=flat-square)
![Documentation](https://img.shields.io/badge/Documentation-Medium-EA580C?style=flat-square)

[![Read Article](https://img.shields.io/badge/READ%20THE%20FULL%20ARTICLE-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@jobanjitsinghamritsar/building-a-production-inspired-jenkins-ci-pipeline-from-automated-testing-to-release-recovery-af11a6b98d61)

</div>

I published a detailed technical walkthrough on Medium documenting the practical engineering journey behind this project.

The article covers step-by-step infrastructure configuration, Jenkins setup, application development, pipeline implementation, practical commands, screenshots, troubleshooting, failure simulation, and application recovery.

**This repository contains the source code and pipeline configuration, while the Medium article provides the complete hands-on implementation guide.**

---

## ⚡ Project Highlights

<div align="center">

![Stages](https://img.shields.io/badge/Pipeline%20Stages-4-2563EB?style=for-the-badge)
![Tests](https://img.shields.io/badge/Automated%20Tests-2-16A34A?style=for-the-badge)
![Polling](https://img.shields.io/badge/SCM%20Polling-5%20Minutes-0891B2?style=for-the-badge)
![Agent](https://img.shields.io/badge/Linux%20Agent-Dedicated-7C3AED?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality%20Gate-Validated-EA580C?style=for-the-badge)

</div>

| Capability | Implementation |
|---|---|
| 🐳 Containerized infrastructure | Docker-based Jenkins controller and agent |
| 💾 Persistent storage | Dedicated Jenkins Docker volume |
| ⚙️ Distributed execution | Dedicated Linux build agent |
| 🔄 Continuous Integration | Automated GitHub SCM polling |
| 📝 Pipeline as Code | Declarative Jenkinsfile |
| 🧪 Automated testing | Pytest and JUnit reporting |
| 🛡️ Quality gates | Failure-based pipeline termination |
| 📦 Artifact management | Versioned and fingerprinted release packages |
| 🔧 Reliability engineering | Failure detection and recovery workflow |

---

## 🏗 System Architecture

```mermaid
flowchart TD
    A["👨‍💻 Developer"] -->|Commit and Push| B["GitHub Repository"]
    B -->|SCM Polling| C["Jenkins Controller"]
    C --- V["Persistent Docker Volume"]
    C -->|WebSocket| D["Linux Build Agent"]
    D --> E["01. Checkout"]
    E --> F["02. Build"]
    F --> G["03. Test"]
    G --> H{"Quality Gate"}
    H -->|PASS| I["04. Package"]
    I --> J["Versioned Artifact"]
    H -->|FAIL| K["Reject Build"]
    G --> L["JUnit Test Reports"]
    K --> M["Developer Fix"]
    M --> B

    style A fill:#475569,color:#fff
    style B fill:#24292F,color:#fff
    style C fill:#D24939,color:#fff
    style D fill:#2496ED,color:#fff
    style V fill:#0891B2,color:#fff
    style E fill:#2563EB,color:#fff
    style F fill:#7C3AED,color:#fff
    style G fill:#EA580C,color:#fff
    style H fill:#D97706,color:#fff
    style I fill:#16A34A,color:#fff
    style J fill:#15803D,color:#fff
    style K fill:#DC2626,color:#fff
    style L fill:#475569,color:#fff
    style M fill:#2563EB,color:#fff
```

The Jenkins controller manages orchestration, scheduling, and build history, while the dedicated Linux agent executes application builds, automated tests, and packaging operations.

Docker provides an isolated execution environment, and persistent storage protects Jenkins configuration from container lifecycle changes.

---

## 🛠 Technology Stack

| Technology | Engineering Responsibility |
|---|---|
| Jenkins | CI orchestration and pipeline execution |
| Docker | Containerization and infrastructure isolation |
| Git & GitHub | Source control and change tracking |
| Python | Application development |
| Flask | REST API framework |
| Pytest | Automated application validation |
| JUnit | Structured test result reporting |
| Groovy | Declarative Pipeline as Code |
| Linux | Build execution environment |
| WebSocket | Controller-agent communication |
| Tar/Gzip | Release artifact packaging |

---

## 🚀 Implementation Journey

### 🔵 Step 01 — Jenkins Infrastructure Deployment

Deployed a containerized Jenkins controller using Docker with a dedicated network and persistent storage.

| Resource | Configuration |
|---|---|
| Controller | `warehouse-controller` |
| Docker image | `jenkins/jenkins:lts-jdk21` |
| Network | `warehouse-net` |
| Volume | `warehouse-jenkins-home` |
| Jenkins URL | `http://localhost:8085` |

Installed the required Jenkins plugins and configured administrator access.

**Engineering outcome:** Established a persistent, reusable CI infrastructure.

---

### 🟣 Step 02 — Distributed Build Architecture

Configured a dedicated Linux build agent with the necessary application build tools.

| Component | Configuration |
|---|---|
| Agent | `warehouse-agent` |
| Agent image | `warehouse-agent:1.0` |
| Agent label | `warehouse-linux` |
| Executors | `1` |
| Communication | WebSocket |
| Build tools | Java, Git, Python and venv |

Resolved initial authentication and connectivity issues by inspecting container logs and validating the agent configuration.

**Engineering outcome:** Separated pipeline orchestration from application build execution.

---

### 🟠 Step 03 — Infrastructure Smoke Testing

Created a freestyle Jenkins job named `warehouse-smoke` to validate the build environment.

The smoke test verified node information, environment variables, workspace creation, build numbers, and shell command execution.

An intentional failure was introduced using:

```bash
exit 1
```

Jenkins correctly identified the unsuccessful execution. Removing the failure restored the smoke job to a successful state.

**Engineering outcome:** Validated agent execution and exit-code-based failure detection.

---

### 🟢 Step 04 — REST API and Automated Testing

Developed a lightweight Warehouse Status API using Python and Flask.

**API Endpoint**

```http
GET /health
```

**Expected Response — HTTP 200 OK**

```json
{
  "service": "warehouse-status",
  "status": "ok"
}
```

Implemented two independent automated tests:

| Test Case | Validation |
|---|---|
| `test_health_status_code` | HTTP response status |
| `test_health_response_body` | JSON response integrity |

Both automated tests passed during local validation.

**Engineering outcome:** Established automated validation of application behavior.

---

### 🔵 Step 05 — GitHub and Jenkins Integration

Created a GitHub repository and integrated it with Jenkins using Pipeline Script from SCM.

| Configuration | Value |
|---|---|
| Repository | `warehouse-status` |
| Pipeline job | `warehouse-ci` |
| Source control | GitHub |
| Branch | `main` |
| Pipeline definition | `Jenkinsfile` |

The application source code, automated tests, dependencies, and pipeline configuration were maintained under version control.

**Engineering outcome:** Established a traceable and reproducible source-controlled CI workflow.

---

### 🟣 Step 06 — Declarative Pipeline as Code

Implemented a four-stage declarative Jenkins pipeline using Groovy.

```mermaid
flowchart LR
    A["📥 Checkout"] --> B["⚙️ Build"]
    B --> C["🧪 Test"]
    C --> D["📦 Package"]

    style A fill:#2563EB,color:#fff
    style B fill:#7C3AED,color:#fff
    style C fill:#EA580C,color:#fff
    style D fill:#16A34A,color:#fff
```

| Pipeline Stage | Responsibility |
|---|---|
| 📥 Checkout | Retrieve source code from GitHub |
| ⚙️ Build | Create Python virtual environment and install dependencies |
| 🧪 Test | Execute Pytest and publish JUnit reports |
| 📦 Package | Generate and archive versioned release artifacts |

Key pipeline features include dedicated agent selection, explicit source checkout, dependency isolation, automated test reporting, artifact fingerprinting, and failure-based pipeline termination.

**Engineering outcome:** Implemented a reproducible and quality-controlled CI pipeline.

---

### 🟡 Step 07 — Automated Build Triggering

Configured Jenkins SCM polling to automatically detect changes in the GitHub repository.

```cron
H/5 * * * *
```

Initially, an empty polling schedule prevented automatic pipeline execution.

I investigated the Jenkins job configuration inside the controller container, identified the missing schedule, and corrected the configuration.

Jenkins subsequently detected commit `972e002` and automatically triggered Build #2.

**Engineering outcome:** Eliminated the requirement for manual build initiation after source code changes.

---

### 🔴 Step 08 — CI Quality Gate and Failure Simulation

Intentionally introduced an incorrect API response while keeping the automated tests unchanged.

The HTTP status validation passed, but the JSON response validation failed.

```mermaid
flowchart LR
    A["Defective Commit"] --> B["Jenkins Pipeline"]
    B --> C["Test Failure"]
    C --> D["Packaging Blocked"]
    C --> E["JUnit Report"]

    style A fill:#475569,color:#fff
    style B fill:#D24939,color:#fff
    style C fill:#DC2626,color:#fff
    style D fill:#991B1B,color:#fff
    style E fill:#2563EB,color:#fff
```

The pipeline correctly reported a failure, demonstrating how automated tests act as a quality gate.

JUnit reporting was configured to execute even when automated tests failed.

**Engineering outcome:** Demonstrated early defect detection and protection against invalid release packages.

---

### 🟢 Step 09 — Application Recovery and Release Validation

Identified a case-sensitive application response mismatch between uppercase `OK` and the expected lowercase `ok`.

The recovery procedure restores the expected response without modifying the automated tests.

```python
"status": "ok"
```

After committing the correction, the recovery pipeline must validate both automated tests and generate a new versioned artifact.

The artifact can be inspected using:

```bash
tar -tzf warehouse-status-4.tar.gz
```

Expected artifact contents:

```text
app.py
requirements.txt
```

**Engineering outcome:** Established a controlled recovery workflow with final build and artifact verification pending.

---

## 📊 Release Validation

| Build | Scenario | Git Commit | Status |
|---|---|---|---|
| #1 | Manual baseline | `2e7ad7d` | 🟢 SUCCESS |
| #2 | Automated SCM trigger | `972e002` | 🟢 SUCCESS |
| #3 | Intentional application defect | `77a0814` | 🔴 FAILURE |
| #4 | Application recovery | Pending verification | 🟡 PENDING |

```mermaid
flowchart LR
    A["Healthy Build"] --> B["Intentional Defect"]
    B --> C["Quality Gate Failure"]
    C --> D["Application Fix"]
    D --> E["Recovery Validation"]

    style A fill:#16A34A,color:#fff
    style B fill:#EA580C,color:#fff
    style C fill:#DC2626,color:#fff
    style D fill:#2563EB,color:#fff
    style E fill:#D97706,color:#fff
```

The release validation lifecycle demonstrates the importance of automated testing, controlled failure, actionable feedback, and verified recovery.

---

## 📂 Repository Structure

```text
warehouse-status/
│
├── 📄 app.py
├── 📄 requirements.txt
├── 📄 Jenkinsfile
├── 📄 README.md
├── 📄 .gitignore
│
└── 📁 tests/
    └── test_health.py
```

| File | Purpose |
|---|---|
| `app.py` | Flask application and health endpoint |
| `requirements.txt` | Application and testing dependencies |
| `Jenkinsfile` | Declarative CI pipeline |
| `tests/test_health.py` | Automated application tests |
| `.gitignore` | Excludes unnecessary local files |
| `README.md` | Project documentation |

---

## 💻 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Joban-Bhangu77/warehouse-status.git

cd warehouse-status
```

### 2. Create a Python virtual environment

```bash
python -m venv .venv
```

**Linux / macOS**

```bash
source .venv/bin/activate
```

**Windows Git Bash**

```bash
source .venv/Scripts/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Execute automated tests

```bash
python -m pytest -v
```

### 5. Start the application

```bash
python app.py
```

### 6. Validate the API

From a separate terminal:

```bash
curl http://localhost:5000/health
```

---

## 🔧 Engineering Challenges & Solutions

| Challenge | Troubleshooting Approach |
|---|---|
| 🔐 Agent authentication failure | Inspected logs and validated the agent secret |
| 🌐 Controller-agent connectivity | Configured shared Docker networking and WebSocket communication |
| 💾 Docker container interruptions | Restarted containers and recovered the persistent Jenkins environment |
| 🔗 GitHub connectivity | Corrected remote repository configuration |
| 🔄 SCM polling failure | Inspected Jenkins XML and corrected the missing schedule |
| 🧪 Application test failure | Used automated test results to identify defective behavior |
| 🔤 Case-sensitive API response | Identified the mismatch between `OK` and `ok` |

These challenges strengthened practical troubleshooting skills across infrastructure, networking, source control, application development, and CI automation.

---

## 🎯 Key Engineering Outcomes

| Area | Achievement |
|---|---|
| Infrastructure | Containerized Jenkins controller and dedicated agent |
| Automation | Four-stage declarative CI pipeline |
| Testing | Two independent automated application tests |
| Integration | Automated source code change detection |
| Reliability | Intentional failure detection and recovery workflow |
| Traceability | Git commit tracking and artifact fingerprinting |
| Documentation | Comprehensive GitHub and Medium technical documentation |

---

## 🧠 Technical Skills Demonstrated

<div align="center">

![CI](https://img.shields.io/badge/Continuous%20Integration-2563EB?style=for-the-badge)
![Pipeline](https://img.shields.io/badge/Pipeline%20as%20Code-7C3AED?style=for-the-badge)
![Docker](https://img.shields.io/badge/Containerization-2496ED?style=for-the-badge)
![Automation](https://img.shields.io/badge/Infrastructure%20Automation-0891B2?style=for-the-badge)
![Testing](https://img.shields.io/badge/Automated%20Testing-16A34A?style=for-the-badge)
![Reliability](https://img.shields.io/badge/Software%20Reliability-EA580C?style=for-the-badge)
![Troubleshooting](https://img.shields.io/badge/Troubleshooting-DC2626?style=for-the-badge)
![Artifacts](https://img.shields.io/badge/Artifact%20Management-475569?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux%20Administration-D97706?style=for-the-badge)

</div>

---

## 🔮 Future Roadmap

The current implementation focuses on Continuous Integration. Future enhancements could extend this project into a complete cloud-native DevSecOps platform.

```mermaid
flowchart LR
    A["Current CI Pipeline"] --> B["Security Scanning"]
    B --> C["Container Registry"]
    C --> D["Kubernetes Deployment"]
    D --> E["Observability"]
    E --> F["Continuous Delivery"]

    style A fill:#16A34A,color:#fff
    style B fill:#2563EB,color:#fff
    style C fill:#7C3AED,color:#fff
    style D fill:#2496ED,color:#fff
    style E fill:#EA580C,color:#fff
    style F fill:#0891B2,color:#fff
```

- SonarQube integration for static code analysis.
- Trivy vulnerability scanning and SBOM generation.
- GitHub webhooks for event-driven builds.
- Docker image publishing to a container registry.
- Kubernetes-based dynamic Jenkins agents.
- Automated deployment and rollback strategies.
- Prometheus and Grafana observability.
- Centralized secrets and credential management.

---

## 🏆 Conclusion

This project demonstrates how a simple Python REST API can be transformed into an automated, quality-controlled software build workflow using modern DevOps engineering practices.

Throughout the implementation, I gained practical experience in containerized infrastructure, distributed Jenkins architecture, Pipeline as Code, automated testing, source control integration, artifact management, and systematic troubleshooting.

The most valuable aspect of this project was not simply achieving successful builds, but intentionally introducing failures to understand how CI pipelines detect defects, preserve diagnostic information, and prevent invalid software from progressing toward release.

> **Successful automation is not just about making processes faster. It is about making them consistent, observable, reliable, and safe.**

This implementation establishes a strong foundation for building advanced CI/CD platforms that incorporate cloud infrastructure, Kubernetes, security automation, observability, and production deployment strategies.

---

## 📚 Documentation & Resources

| Resource | Link |
|---|---|
| 📖 Complete practical walkthrough | [Read my Medium article](https://medium.com/@jobanjitsinghamritsar/building-a-production-inspired-jenkins-ci-pipeline-from-automated-testing-to-release-recovery-af11a6b98d61) |
| ⚙️ Jenkins documentation | [jenkins.io/doc](https://www.jenkins.io/doc/) |
| 🐳 Docker documentation | [docs.docker.com](https://docs.docker.com/) |
| 🧪 Pytest documentation | [docs.pytest.org](https://docs.pytest.org/) |
| 🐍 Flask documentation | [flask.palletsprojects.com](https://flask.palletsprojects.com/) |

---

<div align="center">

## 👨‍💻 Developed By

# Jobanjit Singh

**DevOps Engineering | Site Reliability Engineering | Cloud Infrastructure | DevSecOps**

Passionate about building reliable infrastructure, automating software delivery, and solving complex engineering challenges.

[![GitHub](https://img.shields.io/badge/GitHub-Connect%20with%20Me-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Joban-Bhangu77)
[![Medium](https://img.shields.io/badge/Medium-Technical%20Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@jobanjitsinghamritsar)

### ⭐ Support This Project

If you find this project helpful, consider starring the repository and exploring the complete technical walkthrough on Medium.

---

**Build with Confidence. Automate with Purpose. Engineer for Reliability.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:2563EB,100:06B6D4&height=130&section=footer" width="100%"/>

</div>