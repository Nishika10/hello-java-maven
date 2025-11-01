# Jenkins CI/CD with Docker and Maven

## Introduction
This project demonstrates how to set up a Continuous Integration (CI) pipeline using **Jenkins**, **Docker**, and **Maven** to automatically build a simple Java project.

---

## Tools & Technologies Used
- **Jenkins** (Continuous Integration Tool)
- **Docker** (to run Jenkins container)
- **Java JDK 8/11**
- **Apache Maven**

---

## Setup and Execution Steps

### 1️. Create a Simple Java Maven Project
- Created a folder named `hello-java-maven`.
- Added the following files:
  - `src/main/java/HelloWorld.java`
  - `pom.xml`

### 2. Run Jenkins using Docker
Run the following command in your terminal to start Jenkins inside a Docker container:

```bash
docker run -d -p 8080:8080 --name my-jenkins jenkins/jenkins:lts

```
Then, open Jenkins in your browser at: http://localhost:8080

### 3️. Get the Jenkins Admin Password

Run this command to get the admin password:
```bash
docker exec -it my-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Copy that password and paste it into the Jenkins setup page.


## Jenkins Job Configuration

- **Project Type:** Freestyle Project

- **Source Code Management:** Git (GitHub repository URL)

- **Branch:** main

- **Build Step:** Invoke top-level Maven targets

- **Goals:** clean package

---

## Build Execution

The job was executed in Jenkins to compile the Java application using Maven.

**Build Result:** [INFO] BUILD SUCCESS

**Generated Artifact:** target/hello-1.0.jar

---
## Screenshots


All screenshots related to this project are saved inside the `screenshots/` folder.

| Screenshot | Description |
|-------------|-------------|
| ![Jenkins Dashboard](screenshots/jenkins_dashboard.png) | Jenkins Dashboard showing the job name and successful build status. |
| ![Console Output](screenshots/build_success_console.png) | Console Output displaying the message `[INFO] BUILD SUCCESS`. |

---

## Learning Outcome

- Understood how to run Jenkins inside Docker.

- Learned to integrate Jenkins with GitHub and Maven.

- Executed a complete Java build process using Jenkins automation.

- Observed how Jenkins performs continuous integration with simple build pipelines.