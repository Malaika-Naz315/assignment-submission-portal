# DevOps Assignment 3 – Jenkins CI/CD Pipeline

## Student Information

| Detail | Information |
|---|---|
| Student Name | Malaika Naz |
| Registration Number | FA23-BAI-063 |
| Course | DevOps for Cloud Computing |
| Assignment | Assignment 3 |
| GitHub Repository | [assignment-submission-portal](https://github.com/Malaika-Naz315/assignment-submission-portal) |
| Jenkins Pipeline | FA23-BAI-063-Pipeline |
| Jenkins Agent | fa23-bai-063-jenkins-agent |

---

## 1. Project Overview

This project demonstrates the implementation of a Jenkins-based Continuous Integration (CI) pipeline using a Controller-Agent architecture.

The purpose of this assignment is to automate the software testing process, execute the project on a dedicated Jenkins Agent, generate test reports, and send the reports to a locally running Flask Report Receiver.

The pipeline automatically performs the following tasks:

- Checks out the source code from GitHub.
- Checks the installed Node.js and npm versions.
- Installs project dependencies.
- Executes automated tests.
- Generates JSON and text-based test reports.
- Sends the JSON report to a Flask receiver running on the host computer.
- Archives test reports as Jenkins build artifacts.

## 2. Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Jenkins | CI pipeline automation |
| Docker | Containerization |
| Jenkins Controller | Pipeline management |
| Jenkins Agent | Pipeline execution |
| Git & GitHub | Source code management |
| Node.js | JavaScript runtime |
| npm | Dependency management |
| JavaScript | Project implementation and testing |
| Python | Flask report receiver |
| Flask | Local report receiving service |

## 3. Jenkins Controller-Agent Architecture

This project uses Jenkins Controller-Agent architecture.

**Jenkins Controller:**
- Manages pipeline jobs.
- Schedules and monitors builds.
- Assigns pipeline execution to the configured Agent.

**Jenkins Agent:**
- Executes pipeline stages.
- Checks out the GitHub repository.
- Runs Node.js and npm commands.
- Executes automated tests.
- Generates and transfers test reports.

**Architecture Workflow:**

```text
             GitHub Repository
                     |
                     v
             Jenkins Controller
                     |
                     v
              Jenkins Agent
                     |
          -----------------------
          |          |          |
       Checkout   npm install  npm test
          |          |          |
          -----------------------
                     |
                     v
              Generate Reports
                     |
                     v
          Flask Report Receiver
           (Host Computer: 5001)
                     |
                     v
               testreport.json
                     |
                     v
           Jenkins Build Artifacts
```

## 4. Jenkins Configuration

The Jenkins Pipeline job is named:

`FA23-BAI-063-Pipeline`

The configured Jenkins Agent label is:

`fa23-bai-063-agent`

The Jenkins Agent container is:

`fa23-bai-063-jenkins-agent`

The pipeline is configured to execute on the dedicated Agent instead of running directly on the Controller.

## 5. Pipeline Stages

The Jenkinsfile contains the following stages:

**Stage 1 – Checkout**

Fetches the latest source code from the main branch of the GitHub repository.

**Stage 2 – Check Node and npm**

Verifies the availability of Node.js and npm on the Jenkins Agent.

**Stage 3 – Install Dependencies**

Runs `npm install` to install the required project dependencies.

**Stage 4 – Run Tests**

Runs `npm test` to execute automated tests and generate test reports.

The test results are sent to the Flask receiver.

**Stage 5 – Build Successful**

Displays a success message when all previous stages complete successfully.

## 6. Flask Report Receiver

A Flask-based report receiver runs locally on the host computer, outside Docker.

The receiver is configured to:

- Listen on port 5001.
- Bind to `0.0.0.0`.
- Accept POST requests at `/report`.
- Receive JSON test reports from the Jenkins Agent.
- Save the received report as `testreport.json`.

### Receiver Configuration

The receiver is started using:

```powershell
py receiver_flask.py
```

The Flask application runs at:

`http://127.0.0.1:5001`

The endpoint used by the Jenkins Agent is:

`http://host.docker.internal:5001/report`

The `host.docker.internal` address allows the Docker-based Jenkins Agent to communicate with the Flask service running on the host computer.

**Important:** The Flask receiver must be running before starting the Jenkins pipeline.

## 7. Automated Testing

The project includes three automated test cases:

1. Valid assignment details and submission URL are accepted and saved.
2. Missing registration number is rejected with a validation message.
3. Invalid submission URL is rejected and not saved.

### Test Execution Result

| Test Metric | Result |
|---|---:|
| Total Tests | 3 |
| Passed Tests | 3 |
| Failed Tests | 0 |
| Overall Status | PASSED |

## 8. Test Reports and Build Artifacts

After pipeline execution, the project generates the following reports:

**Local Flask Receiver:**
- `testreport.json`

**Jenkins Build Artifacts:**
- `report-out/testreport.json`
- `report-out/summary.txt`

Jenkins archives the generated reports so they can be accessed from the build page.

The successful pipeline execution confirms that the reports were generated and archived.

The Flask receiver also confirmed successful report delivery with HTTP 200.

## 9. Agent Restart and Execution

The Jenkins Agent was restarted using Docker to verify its connection with the Jenkins Controller.

Docker command:

```powershell
docker restart fa23-bai-063-jenkins-agent
```

The Agent logs confirmed:

- WebSocket connection opened.
- Jenkins Agent successfully connected.
- Agent communication was restored.

This demonstrates the successful reconnection of the Agent after restarting its container.

## 10. How to Execute the Project

Follow these steps to execute the project.

**Step 1 – Clone the Repository**

```bash
git clone https://github.com/Malaika-Naz315/assignment-submission-portal.git
```

**Step 2 – Open the Project Directory**

```bash
cd assignment-submission-portal
```

**Step 3 – Install Dependencies**

```bash
npm install
```

**Step 4 – Start the Local Flask Receiver**

Make sure Python and Flask are installed.

```powershell
py receiver_flask.py
```

Keep the receiver terminal running.

**Step 5 – Start the Jenkins Pipeline**

- Open Jenkins in the browser.
- Navigate to `FA23-BAI-063-Pipeline`.
- Click **Build Now**.
- Monitor the Console Output.
- Verify that all pipeline stages complete successfully.

**Step 6 – Verify the Reports**

Check the local `testreport.json` file and open the Jenkins build artifacts section to verify the generated reports.

## 11. Final Result

The Jenkins CI pipeline was successfully executed using the Controller-Agent architecture.

The final successful execution demonstrated:

- Successful GitHub checkout.
- Successful Node.js and npm verification.
- Successful dependency installation.
- All three automated tests passed.
- Successful JSON report delivery to the Flask receiver (HTTP 200).
- Successful Jenkins artifact archiving.
- Successful Jenkins Agent reconnection after restart.

**Final Pipeline Status: SUCCESS**

**Test Results: 3/3 Passed**

---

## 12. GitHub Repository

Project Source Code:

https://github.com/Malaika-Naz315/assignment-submission-portal

**Submitted By:** Malaika Naz  
**Registration Number:** FA23-BAI-063

**DevOps Assignment 3 – Completed**