pipeline {
	agent any

    environment {
        dockerImage = "tanmxy88/devops_project_1:v1"
        githubRepo = "https://github.com/Tanmaykadam18/Devops_Project_1.git"
        GIT_BRANCH = "main"

    }

	stages {

        // Checkout GitHub Repo
		stage('Checkout GitHub Repo') {
			steps{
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
        stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
        stage('Build Docker Image') {
            steps{
                sh "docker build -t ${dockerImage} ."            
                
            }
        }

        stage('Push Docker Image'){
            steps{
                script {
                    withDockerRegistry(credentialsId: 'docker-credentials', url: 'https://app.docker.com/accounts/tanmxy88/') 

                }{
                    sh "docker push ${dockerImage}"
                }
            }
        } 
        
        stage("Pull Docker Image & Run Container") {
            steps{
                withCredentials([gitUsernamePassword(credentialsId: 'github-credentials', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASSWORD')]) 
                {
                    sh """
                    docker run -d --name devops_project-1 -p 8081:80 ${dockerImage} /bin/bash -c ' 
                        git clone ${githubRepo} &&
                        cd devops_Project_1 && 
                        pwd &&
                        ls -l &&
                        git checkout ${GIT_BRANCH} &&
                        bash hello.sh
                    '
                        """
                }
                
                
            }

        }

        stage("Delete container and image") {
            steps {
                sh """
                    docker stop devops_project-1 || true
                    docker rm devops_project-1 || true
                    docker rmi ${dockerImage} || true
                """
                echo "Container and image deleted successfully."
            }
        }
    }

}
