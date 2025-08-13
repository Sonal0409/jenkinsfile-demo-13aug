pipeline{
    agent any // any available server - the vaailable server is itself
        // which VM(agent) should be run this pipeline
        // this is mandatory section
    tools{
       // which version of tools to use
       // its options
       maven 'mymaven'
    }
    stages{
        // Mandatory
        stage('Clone Repo'){
            steps{ // Mandatory
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
            }
        }
        stage('Compile Code'){
            steps{
                sh 'mvn compile'
            }
        }
        stage('Test Code'){
            steps{
                sh 'mvn test'
            }
        }
          stage('package Code'){
            steps{
                sh 'mvn package'
            }
        }
    }
}
