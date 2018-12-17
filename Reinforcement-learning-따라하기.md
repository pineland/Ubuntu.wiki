* 참조 : https://chunml.github.io/ChunML.github.io/project/Installing-NVIDIA-Docker-On-Ubuntu-16.04/

### 1. nvidia-driver 설치  
MSI노트북(with GTX-1060)에서 Ubuntu 설치에서 nvidia-driver 설치 참조  

### 2. docker 설치   
2.1 기존 old버전 docker 제거  
  `$ sudo apt-get remove docker docker-engine docker.io`  
  `$ sudo apt-get update`  
2.2 install the packages to allow apt to use a repository through HTTPS  
  `$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`  
2.3 add the official GPG key of Docker  
  `$ sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
2.4 Verify that the command below print out 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88:  
  `$ sudo apt-key fingerprint 0EBFCD88`  
2.5 Tell apt to use the stable repository by run the command below:  
  `$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu \  
   $(lsb_release -cs) stable"`  
2.6 Update the apt package index and install Docker CE:  
  `$ sudo apt-get update && sudo apt-get install docker-ce`  
2.7 Check if Docker is installed correctly  
  `$ sudo docker run hello-world`  

### 2. 설치방법  
# nvidia-docker 1.0을 설치한 적이 있으면 아래 스크립트를 실행해준다.  
docker volume ls -q -f driver=nvidia-docker | xargs -r -I{} -n1 docker ps -q -a -f volume={} | xargs -r docker rm -f  
sudo apt-get purge -y nvidia-docker  

※ 참고 : 기존 nvidia-docker, docker 삭제하기  
   - sudo apt-get purge nvidia-docker  
   - rm -rf /var/lib/nvidia-docker  
   - sudo apt-get purge docker-ce  
  
# 레파지토리 추가  
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -  
curl -s -L https://nvidia.github.io/nvidia-docker/ubuntu16.04/amd64/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list  
sudo apt-get update
  
# 패키지 설치  
sudo apt-get install -y nvidia-docker2  

# docker 데몬 내림  
sudo pkill -SIGHUP dockerd  

##3. daemon.json 설정  
nvidia-docker를 쓸 때 /etc/docker/daemon.json를 설정해 두어야 한다. nvidia-docker 설치 시 overwrite할 것인지 물어보는데 기존에 따로 설정해둔 내역이 daemon.json에 있다면 기존 설정파일에 아래의 내용을 추가하면 된다.  
{  
    "runtimes": {  
        "nvidia": {  
            "path": "/usr/bin/nvidia-container-runtime",  
            "runtimeArgs": []  
        }  
    }  
}  

##4. 검증하기  
# Test nvidia-smi with the latest official CUDA image  
docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi  
  
  