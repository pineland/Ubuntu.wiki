## 1. 컨테이너 관리  
### 1.1 컨테이너 생성  
    * docker run -it ubuntu:16.04  ;run명령어는 pull, create, start의 집합체  
### 1.2 컨테이너 목록 확인  
    * docker ps -a  
    * docker inspect <container_name>  ;좀 더 자세한 내용 확인  
### 1.3 컨테이너 이름 변경  
    * docker rename <first_name> <second_name>  
### 1.4 컨테이너 동작 중단  
    * docker stop <container_name> 
    * docker stop $(docker ps -a -q)  ;모든 컨테이너 중단   
### 1.5 컨테이너 삭제  
    * docker rm <container_name> 또는 강제 삭제의 경우 -f 옵션 추가  
    * docker rm $(docker ps -a -q)  ;모든 컨테이너 삭제   
