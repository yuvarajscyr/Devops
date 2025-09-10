Jenkins Installation on Linux

1. Install Java

Jenkins requires Java (LTS works well with Java 17).

Ubuntu / Debian:

sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
openjdk version "21.0.3" 2024-04-16
OpenJDK Runtime Environment (build 21.0.3+11-Debian-2)


2. Add Jenkins Repository & Install

Ubuntu / Debian:

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update

sudo apt-get install jenkins

3. Start Jenkins Service

sudo systemctl enable jenkins
sudo systemctl start jenkins

systemctl status jenkins


http://<IP ADDRESS>:8080

To get the initial admin password:

sudo cat /var/lib/jenkins/secrets/initialAdminPassword

