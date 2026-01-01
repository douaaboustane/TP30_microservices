## CI/CD Pipeline with Jenkins

This section presents the Continuous Integration and Continuous Deployment (CI/CD) pipeline implemented using Jenkins for a Spring Boot application with Docker.

### Jenkins Project Configuration

![Jenkins Project Dashboard](jenkins1.png)

This screenshot shows the Jenkins project dashboard named *my project*, configured as a pipeline for automating the build and deployment process of the application.

### Credentials Management

![Jenkins Credentials](jenkins2.png)

This figure illustrates the credentials configured in Jenkins, including GitHub credentials, Docker registry credentials, and a SonarQube token, which are required to securely access external services during the pipeline execution.

### Pipeline Execution Status

![Jenkins Pipeline Execution](jenkins3.png)

This screenshot displays the execution status of the Jenkins pipeline, confirming that the build process was successfully triggered and completed.

This CI/CD pipeline automates the stages of source code retrieval, build, testing, and containerization, ensuring reliability and consistency in the deployment process.
