Welcome to the cicd-nginx wiki!


![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/1dc46b2e-c6f3-4393-a92d-3b2fb80ccb8b)





Here is my SimPle project to practice CICD with Jenkins 
I use 3 devices to build this project

Jenkins container : 192.168.0.7

Nginx server : 192.168.0.6

SonarQube : 192.168.0.2 

Nexus : 192.168.0.6

Grafana and Promotheus : 192.168.0.1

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


pipeline {
    agent any

    environment {
        GIT_REPO = 'https://github.com/anhviet21781999/cicd-nginx.git'
        NGINX_SERVER = '192.168.0.6'
        NGINX_USERNAME = 'root'
        NGINX_SSH_CREDENTIALS = 'nginx-cicd1'
        SONARQUBE_SERVER_URL = 'http://192.168.0.2:9000'
        SONARQUBE_LOGIN = credentials('sonar') // Use the credential named 'sonar' to authenticate with SonarQube
    }

    stages {
        stage('Fetch Code') {
            steps {
                git branch: 'main', url: env.GIT_REPO
            }
        }

        stage('Run Tests') {
            steps {
                // Run Maven tests
                sh 'mvn clean test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv(installationName: 'sonar') {
                    sh '''
                    export MAVEN_OPTS="--add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED"
                    mvn sonar:sonar -Dsonar.host.url=${SONARQUBE_SERVER_URL} -Dsonar.login=${SONARQUBE_LOGIN}
                    '''
                }
            }
        }

        stage('Deploy to Nginx Server') {
            steps {
                script {
                    sshagent(['nginx-cicd1']) {
                        sh "scp -r ./* ${NGINX_USERNAME}@${NGINX_SERVER}:/var/www/vietanh/html"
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


6/ Using prometheus and grafana to monitoring 

{config file}
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
          # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
  - job_name: "node_exporter"
    static_configs:
      - targets: ["192.168.0.6:9100"]  # Thay đổi địa chỉ IP này thành địa chỉ IP của máy chạy Node Exporter của bạn



![image](https://github.com/anhviet21781999/cicd-nginx/assets/57383797/0f932a68-9dfc-484e-8f63-3703de03ac23)

