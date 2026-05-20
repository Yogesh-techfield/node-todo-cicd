pipeline {
    agent any
    
    stages {
        stage("Code Clone") {
            steps {
                echo "Code Clone Stage"
                checkout scm
            }
        }
        stage("Code Build & Test") {
            steps {
                echo "Code Build Stage"
                sh "docker build -t node-app ."
            }
        }
        stage("Push To DockerHub") {
            steps {
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    echo "Pushing image to DockerHub (requires 'dockerHubCreds' credentials)..."
                    withCredentials([usernamePassword(
                        credentialsId: "dockerHubCreds",
                        usernameVariable: "dockerHubUser", 
                        passwordVariable: "dockerHubPass"
                    )]) {
                        sh 'echo "$dockerHubPass" | docker login -u "$dockerHubUser" --password-stdin'
                        sh "docker image tag node-app:latest ${env.dockerHubUser}/node-app:latest"
                        sh "docker push ${env.dockerHubUser}/node-app:latest"
                    }
                }
            }
        }
        stage("Deploy") {
            steps {
                echo "Deploying Node application..."
                sh "docker compose down && docker compose up -d --build"
            }
        }
    }
}

