Welcome to the Jenkins-practice wiki!

## Pipeline To call a specific directory inside a git repo 

pipeline {
    agent any

    stages {
        stage('Git checkout(specific dir)') {
            steps {
                git branch: 'main', url: 'https://github.com/jyotisingh10061999/Terraform-9am-practice.git'
            }
        }
         stage('specific director') {
            steps {
                dir('Day-5-customNW') {
                    // some block
                }
            }
        }
         stage('terraform init') {
            steps {
                sh 'terraform init'
                sh 'terraform plan'
            }
        }
    }
}

<img width="832" height="724" alt="image" src="https://github.com/user-attachments/assets/4d2e47dd-26b1-44e8-9bc5-46192271db88" />




