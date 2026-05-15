pipeline{
    agent any

    stages{

        stage("Checkout"){
            steps{
                echo "========executing checkout========"
                checkout scm
            }
        }

        stage("Build Docker Image"){
            steps{
                script{
                    echo "========building docker image========"
                    bat 'docker build -t userresource-image:latest .'
                }
            }
        }

        stage("Deploy Docker Container"){
            steps{
                script{

                    bat 'docker stop userresource-container || exit 0'
                    bat 'docker rm userresource-container || exit 0'

                    bat 'docker run -d -p 5000:5000 --name userresource-container userresource-image:latest'
                }
            }
        }
    }
}