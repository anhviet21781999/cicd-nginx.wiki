Welcome to the cicd-nginx wiki!


![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/df58079f-33d0-43db-b5dc-413717e20594)




Here is my SimPle project to practice CICD with Jenkins 
I use 3 devices to build this project
Jenkins container : 192.168.0.7
Nginx server : 192.168.0.6
SonarQube : 192.168.0.2 
Nexus : 192.168.0.6

1/ install and config Docker
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

2/ Install and config Jenkins:
--- Install jenkins container them map port and mount volumes
docker run -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

3/ Install plugins:
--- Maven , github , groovy ,...

4/ add webhook to auto fetch code to jenkins when user push
--- install ngrok to map local ip with dns
root@ubuntu-bionic:/var/opt# curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list && sudo apt update && sudo apt install ngrok
--- add webhook
![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/9730c278-458d-45ff-ab36-5a2bd7103b9d)


4/ Add GIT credential in Jenkins and ssh key from device to GITHUB

https://www.geeksforgeeks.org/how-to-add-git-credentials-in-jenkins/




--- generate ssh key
ssh-keygen -t rsa
cat ~/.ssh/id_rsa.pub 
--- then copy this file to [github ](https://github.com/settings/ssh/new)

5/ Install and interage sonarqube with jenkins
![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/0d0622ae-6114-47aa-99c1-3051d3fb72ed)

$> docker run -d --name sonarqube \
    -p 9000:9000 \
    -e SONAR_JDBC_URL=... \
    -e SONAR_JDBC_USERNAME=... \
    -e SONAR_JDBC_PASSWORD=... \
    -v sonarqube_data:/opt/sonarqube/data \
    -v sonarqube_extensions:/opt/sonarqube/extensions \
    -v sonarqube_logs:/opt/sonarqube/logs \
    <image_name>

access web : http://localhost:9000/ . Usr/pass : admin/admin


6/ Create pipeline project 
![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/8cd1832d-b7e5-4fe5-8322-67bc10c3166e)

--- pipeline {
    agent any

    environment {
        GIT_REPO = 'https://github.com/anhviet21781999/cicd-nginx.git'
        NGINX_SERVER = '192.168.0.6'
        NGINX_USERNAME = 'root'
        NGINX_SSH_CREDENTIALS = 'nginx-cicd1'
    }

    stages {
        stage('Fetch Code') {
            steps {
                script {
                    try {
                        git branch: 'main', url: env.GIT_REPO
                    } catch (Exception e) {
                        echo "Failed to fetch code from the repository: ${e.message}"
                        error("Failed to fetch code from the repository")
                    }
                }
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    try {
                        sh 'mvn clean test' 
                    } catch (Exception e) {
                        echo "Tests failed: ${e.message}"
                        error("Tests failed")
                    }
                }
            }
        }

        stage('Deploy to Nginx Server') {
            steps {
                script {
                    try {
                        sshagent(['nginx-cicd1']) {
                            // Copy các file đã được thay đổi và cập nhật tên lên máy chủ Nginx
                            sh "scp -r ./* ${env.NGINX_USERNAME}@${env.NGINX_SERVER}:/var/www/vietanh/html"
                        }
                    } catch (Exception e) {
                        echo "Failed to deploy to Nginx Server: ${e.message}"
                        error("Failed to deploy to Nginx Server")
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished successfully!'
        }
        failure {
            echo 'Pipeline failed :('
        }
    }
}
![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/c7873af0-c6a4-402d-9b53-9b6f512811b1)




