pipeline {
    agent any
    options {
        skipStagesAfterUnstable()
    }
    stages {
        stage('Build') {
            steps {
                sh 'echo build step'
            }
        }
        stage('Test'){
            steps {
                sh 'echo Test step'
                
            }
        }
        stage('Deploy') {
            steps {
               sh 'echo Deploy step'
               //error "echo error"

            }
        }
    }

    post{

        always{

           echo "always execute"
        }
        success{

             echo "this is success"

        }
        failure{
            echo "this is failure"
        }
    }
}