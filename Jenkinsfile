pipeline {

    agent { label 'slave1' }

    parameters {
        choice(
            name: 'NAMESPACE',
            choices: ['stage', 'qa', 'prod'],
            description: 'Select Kubernetes Deployment Environment'
        )
    }

    environment {
        JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
        PATH = "${JAVA_HOME}/bin:${env.PATH}"

        DOCKERHUB_CREDENTIALS = credentials('dockerloginId')
        IMAGE_NAME = 'pulkitjain339/bankingwebappexperiment'
        IMAGE_TAG = "v${BUILD_NUMBER}"
    }
    stages {
		stage('SCM_Checkout') {
            steps {
                echo 'Perform SCM Check out'
                git 'https://github.com/pulkitpan/BankingWebApp.git'
            }
            post {
                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: SCM Checkout - Build #${BUILD_NUMBER}",
                        body: """
                        
						SCM Checkout Failed.
                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}
                        
						Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
            }
        }
        stage('Application Build') {
            steps {
                echo 'Perform Application Build'
                sh 'mvn clean package'
            }
			post {
                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: Application Build - Build #${BUILD_NUMBER}",
                        body: """
                        Application Build Failed.

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}

                        Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
            }
        }
        stage('Build Application Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
            post {
                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: Docker Image Build - Build #${BUILD_NUMBER}",
                        body: """
                        Docker Image Build Failed.

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}
                        Image: ${IMAGE_NAME}:${IMAGE_TAG}

                        Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
            }
        }
        stage('Docker login') {
            steps {
                sh '''
                    echo "$DOCKERHUB_CREDENTIALS_PSW" |	docker login -u "$DOCKERHUB_CREDENTIALS_USR" --password-stdin
                '''
            }
            post {
                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: Docker Login - Build #${BUILD_NUMBER}",
                        body: """
                        Docker Login Failed.

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}

                        Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
            }
        }

        stage('Publish to Docker Registry') {
            steps {
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
            }
            post {
                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: Docker Push - Build #${BUILD_NUMBER}",
                        body: """
                        Docker Image Push Failed.

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}
                        Image: ${IMAGE_NAME}:${IMAGE_TAG}

                        Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
            }
        }
        stage('Deploy to kubernetes') {
            steps {

                sh """
                    sed -i 's|__IMAGE__|${IMAGE_NAME}|g' bankingdeploy_${params.NAMESPACE}.yaml
                    sed -i 's|__VERSION__|${IMAGE_TAG}|g' bankingdeploy_${params.NAMESPACE}.yaml
                    sed -i 's|__NAMESPACE__|${params.NAMESPACE}|g' bankingdeploy_${params.NAMESPACE}.yaml
                """
                script {
                    sshPublisher(
                        publishers: [
                            sshPublisherDesc(
                                configName: 'Kubernetes_master_server',
                                transfers: [
                                    sshTransfer(
                                        cleanRemote: false,
                                        excludes: '',
                                        execCommand: """
                                            set -e
                                            kubectl create namespace ${params.NAMESPACE} --dry-run=client -o yaml | kubectl apply -f -
                                            kubectl apply -n ${params.NAMESPACE} -f bankingdeploy_${params.NAMESPACE}.yaml
                                        """,
                                        execTimeout: 120000,
                                        flatten: false,
                                        makeEmptyDirs: false,
                                        noDefaultExcludes: false,
                                        patternSeparator: '[, ]+',
                                        remoteDirectory: '',
                                        remoteDirectorySDF: false,
                                        removePrefix: '',
                                        sourceFiles: "bankingdeploy_${params.NAMESPACE}.yaml"
                                    )
                                ],
                                usePromotionTimestamp: false,
                                useWorkspaceInPromotion: false,
                                verbose: true
                            )
                        ],
                        failOnError: true
                    )
                }
            }
            post {
                success {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "SUCCESS: Kubernetes Deployment - Build #${BUILD_NUMBER}",
                        body: """
                        Kubernetes Deployment Successful!

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}
                        Docker Image: ${IMAGE_NAME}:${IMAGE_TAG}

                        Status: SUCCESS

                        Build URL:
                        ${BUILD_URL}
                        """
                    )
                }

                failure {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "FAILURE: Kubernetes Deployment - Build #${BUILD_NUMBER}",
                        body: """
                        Kubernetes Deployment Failed!

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}
                        Docker Image: ${IMAGE_NAME}:${IMAGE_TAG}

                        Status: FAILURE

                        Console Output:
                        ${BUILD_URL}console
                        """
                    )
                }
                aborted {
                    mail(
                        to: "pulkitpan1000@gmail.com",
                        subject: "ABORTED: Kubernetes Deployment - Build #${BUILD_NUMBER}",
                        body: """
                        Kubernetes Deployment Aborted!

                        Job Name: ${JOB_NAME}
                        Build Number: ${BUILD_NUMBER}
                        Namespace: ${params.NAMESPACE}

                        Status: ABORTED

                        Build URL:
                        ${BUILD_URL}
                        """
                    )
                }
            }
        }
    }
}
