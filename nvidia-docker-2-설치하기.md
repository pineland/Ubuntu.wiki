* 참조 : https://chunml.github.io/ChunML.github.io/project/Installing-NVIDIA-Docker-On-Ubuntu-16.04/

### 1. nvidia-driver 설치  
MSI노트북(with GTX-1060)에서 Ubuntu 설치에서 nvidia-driver(410) 설치 참조  

### 2. docker 설치   
2.1 기존 old버전 docker 제거  
`  $ sudo apt-get remove docker docker-engine docker.io`  
`  $ sudo apt-get update`  
  
2.2 install the packages to allow apt to use a repository through HTTPS  
`  $ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`  
  
2.3 add the official GPG key of Docker  
`  $ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
2.4 Verify that the command below print out 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88:  
`  $ sudo apt-key fingerprint 0EBFCD88`  
  
2.5 Tell apt to use the stable repository by run the command below:  
`  $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \  
   $(lsb_release -cs) stable"`  
2.6 Update the apt package index and install Docker CE:  
`  $ sudo apt-get update && sudo apt-get install docker-ce`  
  
2.7 Check if Docker is installed correctly  
`  $ sudo docker run hello-world`  
  
### 3. NVIDIA docker 설치  
3.1 remove NVIDIA docker 1.0 (if installed):  
`  $ sudo docker volume ls -q -f driver=nvidia-docker | \  
     xargs -r -I{} -n1 docker ps -q -a -f volume={} | \  
     xargs -r docker rm -f`  
`  $ sudo apt-get purge -y nvidia-docker`  
  
3.2 Add the necessary repository, then update the apt package index:  
`  $ sudo curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \  
  sudo apt-key add -`
`  $ sudo curl -s -L https://nvidia.github.io/nvidia-docker/ubuntu16.04/amd64/nvidia-docker.list | \  
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list`  
`  $ sudo sudo apt-get update`  
  
3.3 Install docker  
`  $ sudo apt-get install -y nvidia-docker2`  

3.4 Shutdown the existing docker daemon  
`  $ sudo pkill -SIGHUP dockerd`  
  
3.5 Verify the installation by running the latest CUDA image  
`  $ sudo docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi`  
  
### 4. sudo 없이 사용하기  
`  $ sudo groupadd docker`  
`  $ sudo gpasswd -a $USER docker`  
`  Either `newgrp docker` or logout/in  
`  $ docker run hello-world`  
