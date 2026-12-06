pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'eu-north-1'
    }

    stages {
        stage('Checkout') {
            steps {
                dir('infra') {
                    git branch: 'main',
                        url: 'https://github.com/devops-team02/the-great-books-infrastructure.git',
                        credentialsId: 'github-credentials'
                }
            }
        }

        stage('Packer & Ansible') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    dir('infra/packer') {
                        sh '''
                            packer init aws-base.pkr.hcl
                            packer build aws-base.pkr.hcl
                            packer init roles.pkr.hcl
                            for dir in ansible/roles/*/; do
                                role=$(basename "$dir")
                                [ "$role" != "common" ] && packer build -var="role=$role" roles.pkr.hcl
                            done
                        '''
                    }
                }
            }
        }

        stage('Terraform Deploy') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    dir('infra/envs/dev') {
                        sh '''
                            terraform init
                            terraform apply -auto-approve
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}