* 참조 : http://www.kwangsiklee.com/2018/02/%EC%A0%95%EB%A6%AC-ubuntu%EC%84%9C%EB%B2%84%EC%97%90-nvidia-docker-%EC%84%A4%EC%B9%98-%ED%95%98%EA%B8%B0/

### 1. 사전설치
nvidia-docker 설치전 아래의 사항들이 설치되어 있어야 한다.  
* nvidia driver  
* docker  

## 2. 설치방법  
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
  
  