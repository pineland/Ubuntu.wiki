## 1. 컨테이너 관리  
### 1.1 컨테이너 생성  
    * docker run -it ubuntu:16.04 /bin/bash  ;run명령어는 pull, create, start의 집합체  
    * 여러 생성 옵션들 : docker run -d -v /home/pineland:/ -e PATH=cur_path --name <container_name> -link wordpressdb:mysql
### 1.2 컨테이너 목록 확인  
    * docker ps -a  
    * docker inspect <container_name>  ;좀 더 자세한 내용 확인  
### 1.3 컨테이너 이름 변경  
    * docker rename <first_name> <second_name>   
### 1.5 컨테이너 외부에 노출하기(외부 단말기에서 컨테이너 내의 응용프로그램 접속)  
    * docker run -it --name <container_name> -p 80:80 <이미지명>  
    * docker run -it --name <container_name> -p 80:80 -p 7777:7777 <이미지명>  ;여러개의 포트 매핑  
    * docker run -it --name <container_name> -p 192.168.0.100:7777:80 <이미지명>  ;호스트의 특정 ip를 사용  
    * docker port <container_name>  ;port 매핑현황 확인  
### 1.5 컨테이너 간에 컨테이너명으로 접근하기    
    * docker run <container_name> --link 컨테이너명(A):컨테이너명(B)  
### 1.6 컨테이너에 들어가지 않고 특정 명령어 실행하기  
    * docker exec <container_name> ping -c webserver  
### 1.7 컨테이너에 들어가지 않고 특정 명령어 실행하기  
    * docker exec <container_name> ls  
### 1.7 호스트 볼륨 공유(디렉토리 단위, 파일 단위)
    * docker exec -v /home/pineland:/root -v /usr/abc.txt:/usr/abc.txt --name container1 ubuntu:16.04   
    * docker run -it --name container2 --volumes-from container1 ubuntu:16.04 && \  
        docker run -it --name container3 --volumes-from container1 ubuntu:16.04  
        ; container1의 공유된 디렉토리(파일)를 container2,3이 함께 공유
    * docker volume create --name myvolume  
    * docker volume ls  ;생성된 volume 확인  
    * docker run -it --name myvolume_1 -v myvolume:/root/ ubuntu:16.04  
    root@60f13cc434:~# echo hello, volume! >> /root/volume  
    * docker run -it --name myvolume_2 -v myvolume:/root/ ubuntu:16.04  
    root@60f13cc434:~# cat /root/volume
        hello, volume!  
    * docker inspect --type volume myvolume  ;myvolume의 물리적인 저장위치 등 상세정보 확인  
### 1.7 컨테이너를 중단하지 않고 빠져나오기 : ctrl + P, Q  
### 1.4 컨테이너 동작 중단  
    * docker stop <container_name>  
    * docker stop $(docker ps -a -q)  ;모든 컨테이너 중단   
### 1.4 중단된 컨테이너 (재)시작  
    * docker start <container_name>  또는 docker restart <container_name>  
### 1.5 컨테이너 삭제  
    * docker rm <container_name> 또는 강제 삭제의 경우 -f 옵션 추가   
    * docker rm $(docker ps -a -q)  ;모든 컨테이너 삭제  
