Step-by-step notes
Docker Containers in aws
Step one Download aws cli:
$ curl “https://s3.amazonaws.com/aws-cli/awscli-bundle.zip” -o “awscli-bundle.zip”
$ unzip awscli-bundle.zip
$ sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
$ /usr/local/bin/aws --version
Step two Launch and instance
in Console select instance
aws select Ubuntu image
Choose an instance type
create a new key pair
Launch instance
conect and set the permissions
coonect in the terminal with the ssh -i namekeypair ubuntu@…
Deploying Docker
Uninstall old versions: $ sudo apt-get remove docker docker-engine docker.io containerd runc
Set up Repository : $sudo apt-get update
Add the docker ceo repo: $ sudo yum-config-manager 
–add-repo 
https://download.docker.com/linux/centos/docker-ce.repo
Install packages: sudo apt-get install 
apt-transport-https 
ca-certificates 
curl 
gnupg-agent 
software-properties-common
Add Docker’s official GPG key:$ sudo apt-key fingerprint 0EBFCD88
pub rsa4096 2017-02-22 [SCEA]
9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
uid [ unknown] Docker Release (CE deb) docker@docker.com
sub rsa4096 2017-02-22 [S]
6. Install the latest version of Docker Engine: $ sudo apt-get install docker-ce docker-ce-cli containerd.io
8. sudo groupadd docker
9. sudo usermod -aG docker $USER
10. log out
11. log in again
12. docker run hello-world