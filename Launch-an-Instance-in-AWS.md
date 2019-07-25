# Docker Containers in AWS

We looked at AWS S3 with the idea to mount the data as volume to Docker, but S3 is an object store, not a file system. One way is to have S3 trigger a message to SQS when new objects are added to the bucket. Then you can code your application running in the Docker container to poll SQS for new messages, and use the S3 location in the message to copy the object from S3 to local storage (using the appropriate AWS SDK) for processing.


## Download aws cli:
```
$ curl “https://s3.amazonaws.com/aws-cli/awscli-bundle.zip” -o “awscli-bundle.zip”
$ unzip awscli-bundle.zip
$ sudo ./awscli-bundle/install -i /usr/local/aws -b /usr/local/bin/aws
$ /usr/local/bin/aws --version
```

## Launch an instance
In console select instance

1. In AWS select Ubuntu image
2. Choose an instance type
3. Create a new key pair
4. Launch instance
5. Connect and set the permissions
6. Connect in the terminal with the ssh -i namekeypair ubuntu@…

## Deploying Docker

1. Uninstall old versions: $ sudo apt-get remove docker docker-engine docker.io containerd runc
2. Set up Repository : $sudo apt-get update
3. Add the docker ceo repo: $ sudo yum-config-manager –add-repo 

https://download.docker.com/linux/centos/docker-ce.repo
```
# Install packages
$ sudo apt-get install 
$ apt-transport-https 
$ ca-certificates 
$ curl 
$ gnupg-agent 
$ software-properties-common
# Add Docker’s official GPG key
$ sudo apt-key fingerprint 0EBFCD88
$ pub rsa4096 2017-02-22 [SCEA]
$ 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88
$ uid [ unknown] Docker Release (CE deb) docker@docker.com
$ sub rsa4096 2017-02-22 [S]
# Install the latest version of Docker Engine: $ sudo apt-get install docker-ce docker-ce-cli containerd.io
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
# log out
# log in again
$ docker run hello-world
```