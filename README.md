**BankingWebApp Project Overview:**

BankingWebApp is a banking web java application used in a DevOps CI/CD project.
The main goal of DevOps project is to automate the process of building, testing, packaging, and deploying the application.

**1. Technologies Used**
Git: Tracks changes in the application code
GitHub: Stores the source code
Jenkins: Automates the CI/CD pipeline
Maven:	Builds the Java application
Docker:	Packages the application into a container
Docker Hub: Stores Docker images
Kubernetes: Deploys and manages application containers
Prometheus: Collects monitoring metrics
Grafana: Displays monitoring dashboards

**2. How The Project Works**

The intended workflow is:

Developer: Makes changes to the banking application.
GitHub: Stores the updated code.
Jenkins: Automatically starts the pipeline when triggered.
Maven: Builds the application.
Docker: Creates a Docker image.
Docker Hub: Stores the image.
Kubernetes: Deploys the application.
Prometheus and Grafana: Monitor application performance.

**3. Deployment Environments:**

Project uses three deployment environments:

Stage: For initial testing.
QA: For quality testing.
Prod: For the production application.
Jenkins pipeline is designed to let us select the target environment.

**4. Monitoring:-**

we are also integrating Prometheus and Grafana to monitor:
CPU utilization
Memory utilization
Disk space utilization
Kubernetes nodes and pods

**JenkinsFile Explaination:**

**1. Pipeline Configuration:**

Agent

agent { label 'slave1' }
This tells Jenkins to execute the pipeline on the Jenkins agent named slave1.

**2. Parameters:**

parameters {
    choice(
        name: 'NAMESPACE',
        choices: ['stage', 'qa', 'prod'],
        description: 'Select Kubernetes Deployment Environment'
    )
}

Before running the pipeline manually, Jenkins allows us to select an environment:

stage: Staging environment
qa: Testing environment
prod: Production environment
Example: If you select qa, the pipeline uses bankingdeploy_qa.yaml.

**2. Environment Variables:**

environment {
    JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
    PATH = "${JAVA_HOME}/bin:${env.PATH}"
 
    DOCKERHUB_CREDENTIALS = credentials('dockerloginId')
    IMAGE_NAME = 'pulkitjain339/bankingwebapp'
    IMAGE_TAG = "v${BUILD_NUMBER}"
}

JAVA_HOME: Defines the Java installation location
PATH: Makes Java commands available
DOCKERHUB_CREDENTIALS: Retrieves Docker Hub credentials from Jenkins
IMAGE_NAME: Defines the Docker image repository
IMAGE_TAG: Creates a version using the Jenkins build number

**Example:**

If Jenkins runs build number 25:
pulkitjain339/bankingwebapp:v25
This helps us identify which application version was deployed.

**3. Jenkins Pipeline Stages:-**

Pipeline contains six stages.

**Stage 1: SCM_Checkout**

git 'https://github.com/pulkitpan/BankingWebApp.git'
Purpose: Downloads the application source code from GitHub to the Jenkins workspace.
If checkout fails, Jenkins sends an email notification.

**Stage 2: Application Build**

sh 'mvn clean package'
Purpose: Builds the Java application using Maven.
clean: Removes previous build files.
package: Compiles, tests, and packages the application according to the Maven configuration.
If the build fails, Jenkins sends a failure email.

**Stage 3: Build Application Image**

sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
Purpose: Creates a Docker image using the Dockerfile.
For example:
pulkitjain339/bankingwebapp:v25

**Stage 4: Docker Login**

sh '''
    echo "$DOCKERHUB_CREDENTIALS_PSW" |
    docker login -u "$DOCKERHUB_CREDENTIALS_USR" --password-stdin
'''
Purpose: Authenticates Jenkins with Docker Hub.
The username and password come from Jenkins credentials.
This avoids writing the Docker Hub password directly in the Jenkinsfile.
If the build fails, Jenkins sends a failure email.

**Stage 5: Publish to Docker Registry**

sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
Purpose: Uploads the Docker image to Docker Hub.
For example:
pulkitjain339/bankingwebapp:v25
Kubernetes can then download this image during deployment from container registry like dockerhub
If the build fails, Jenkins sends a failure email.

**Stage 6: Deploy to Kubernetes**

This is the final stage.
It performs three main tasks.

**Task 1: Update the Kubernetes YAML file**

Pipeline replaces placeholders:
Placeholder	Example replacement
__IMAGE__	pulkitjain339/bankingwebapp
__VERSION__	v25
__NAMESPACE__	qa

**Task 2: Transfer the YAML file**

The sshPublisher step transfers the selected YAML file from Jenkins to your Kubernetes master server.

**Task 3: Deploy the application**

kubectl create namespace qa --dry-run=client -o yaml | kubectl apply -f -
This creates the namespace if it does not already exist
kubectl apply -n qa -f bankingdeploy_qa.yaml
This applies the Kubernetes configuration.
Example: If you select qa, Jenkins deploys the application into the qa namespace.

**4. Email Notifications:**

Pipeline uses the Jenkins Email Notification plugin through the mail step.

It sends notifications when:

GitHub checkout fails.
Maven build fails.
Docker image creation fails.
Docker login fails.
Docker image push fails.
Kubernetes deployment succeeds, fails, or is aborted during that stage.

The email includes useful information such as:

Jenkins job name
Build number
Selected namespace
Docker image version
Build URL

**Key Benefits**

Automation: Reduces manual build and deployment activities.
Consistency: Uses a defined pipeline for application delivery.
Version Control: Tracks source code changes through Git and GitHub.
Containerization: Packages the application using Docker.
Environment Management: Supports separate Stage, QA, and Production deployments.
Monitoring: Provides visibility into application and infrastructure performance.
Notifications: Helps identify pipeline failures and deployment results.
