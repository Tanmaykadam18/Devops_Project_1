pipeline {

    agent any

    stages {
        stage('Checkout github repo') {
            steps {
                git branch: 'main', credentialsId: 'github-credentials', url: 'https://github.com/Tanmaykadam18/Devops_Project_1'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv(installationName: 'MySonarqube',credentialsId: 'my-project-token1') {
                    withCredentials([string(credentialsId: 'my-project-token1', variable: 'SonarQubetoken')]) {
                        script {
                            def scannerHome = tool 'sonar-scanner'
                            sh """
                                ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectkey=Devops_Project_1 \
                                -Dsonar.sources=. \
                                -Dsonar.host.url=http://54.205.172.175:9000/ \
                                -Dsonar.login=${SonarQubetoken}                           
                                
                             """

                        }

                    }                    

                }
            }

        }
    }

}
