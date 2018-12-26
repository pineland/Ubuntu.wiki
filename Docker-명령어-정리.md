## 0. 도커 서비스 관리   
### 0.1 서비스 시작/중지  
    $ service docker start(또는 stop)  
  
***

## 1. 컨테이너 관리  
### 1.1 컨테이너 생성  
    $ docker run -it ubuntu:16.04 /bin/bash  ;run명령어는 pull, create, start의 집합체  
    $ 여러 생성 옵션들 : docker run -d -v /home/pineland:/ -e PATH=cur_path --name <container_name> -link wordpressdb:mysql
### 1.2 컨테이너 목록 확인  
    $ docker ps -a  
    $ docker inspect <container_name>  ;좀 더 자세한 내용 확인  
### 1.3 컨테이너 이름 변경  
    $ docker rename <first_name> <second_name>   
### 1.4 컨테이너 외부에 노출하기(외부 단말기에서 컨테이너 내의 응용프로그램 접속)  
    $ docker run -it --name <container_name> -p 80:80 <이미지명>  
    $ docker run -it --name <container_name> -p 80:80 -p 7777:7777 <이미지명>  ;여러개의 포트 매핑  
    $ docker run -it --name <container_name> -p 192.168.0.100:7777:80 <이미지명>  ;호스트의 특정 ip를 사용  
    $ docker port <container_name>  ;port 매핑현황 확인  
### 1.5 컨테이너 간에 컨테이너명으로 접근하기    
    $ docker run <container_name> --link 컨테이너명(A):컨테이너명(B)  
### 1.6 컨테이너에 들어가지 않고 특정 명령어 실행하기  
    $ docker exec <container_name> ping -c webserver  
### 1.7 호스트 볼륨 공유(디렉토리 단위, 파일 단위)
    $ docker exec -v $(pwd)/dock_dir/:/root -v /usr/abc.txt:/usr/abc.txt --name container1 ubuntu:16.04   
    $ docker run -it --name container2 --volumes-from container1 ubuntu:16.04 && \  
        docker run -it --name container3 --volumes-from container1 ubuntu:16.04  
        ; container1의 공유된 디렉토리(파일)를 container2,3이 함께 공유
    $ docker volume create --name myvolume  
    $ docker volume ls  ;생성된 volume 확인  
    $ docker run -it --name myvolume_1 -v myvolume:/root/ ubuntu:16.04  
    root@60f13cc434:~# echo hello, volume! >> /root/volume  
    $ docker run -it --name myvolume_2 -v myvolume:/root/ ubuntu:16.04  
    root@60f13cc434:~# cat /root/volume
        hello, volume!  
    $ docker inspect --type volume myvolume  ;myvolume의 물리적인 저장위치 등 상세정보 확인  
### 1.8 컨테이너를 중단하지 않고 빠져나오기 : ctrl + P, Q  
    $ docker attach <container_name>  ;컨테이너에 다시 들어가기    
    * 컨테이너를 중단하고 빠져나오기 : exit    
### 1.9 컨테이너 동작 중단  
    $ docker stop <container_name>  
    $ docker stop $(docker ps -a -q)  ;모든 컨테이너 중단   
### 1.10 중단된 컨테이너 (재)시작  
    $ docker start <container_name>  또는 docker restart <container_name>  
### 1.11 컨테이너 삭제  
    $ docker rm <container_name> 또는 강제 삭제의 경우 -f 옵션 추가   
    $ docker rm $(docker ps -a -q)  ;모든 컨테이너 삭제  
  
***

## 2. 네트워크 관리(시작하세요! 도커 pp.46 ~)    
### 2.1 네트워크의 바인딩 현황 확인(시작하세요! 도커 pp.48 그림 참조)  
    $ brctl show docker0  
### 2.2 네트워크 목록 확인  
    $ docker network ls  
### 2.3 네트워크의 자세한 정보 확인  
    $ docker network inspect <driver_name>  ;subnet, gateweay, bridge 정보 등 확인  
### 2.4 브리지 네트워크 생성  
    ※ 브리지 네트워크 : 컨테이너의 가상 네트워크 인터페이스(veth..)와 호스트 컴퓨터의 네트워크 인터페이스(eth..)를 이어주는 역할  
    $ docker network create --driver bridge mybridge  
    $ docker run -it --name mynetwork_container --net mybridge \  
        ubuntu:16.04  ;위에서 생성한 mybridge를 통하여 네트워크 연결  
    root@60f13cc434:~# ifconfig  
    eth0    Link encap:Ethernet HWaddr 02:42:ac:12:00:00:02  
            inet addr:172.18.0.2 Bcast:0.0.0.0 Mast:255.255.0.0  ;새로운 IP대역이 할당됨   
### 2.5 네트워크의 subnet, gateway, IP 할당범위 임의 할당  
    $ docker network create --driver=bridge --subnet=172.72.0.0/16 \  
        --ip-range=172.72.0.0/24 --gateway=172.72.0.1 my_custom_network  
### 2.6 호스트 네트워크 설정 : 호스트 네트워크를 그대로 사용하기 위함   
    $ docker run -it --name network_host --net host ubuntu:16.04  
    root@60f13cc434:~# ifconfig  ;호스트 네트워크와 동일함  
    => 컨테이너 내부의 애플리케이션을 별도의 포트 포워딩 없이 바로 서비스할 수 있다.  
### 2.7 컨테이너 네트워크 : 컨테이너 간에 네트워크 환경(IP, MAC) 공유   
    $ docker run -it -d --name network_container1 ubuntu:16.04  
    $ docker run -it -d --name network_container2 \  
        --net container:network_container1 ubuntu:16.04  
    => network_container1과 network_container2가 네트워크 환경 공유  
    $ docker exec network_container1(또는 network_container1) ifconfig  
### 2.8 하나의 컨테이너에서 동시에 여러 컨테이너 연결하기( 브리지 네트워크와 --net-alias 이용)  
    $ docker network create --driver bridge mybridge     
    $ docker run -it -d --name network_alias_container1 \   
        --net mybridge --net-alias alicek106 ubuntu:16.04  
    $ docker run -it -d --name network_alias_container2 \   
        --net mybridge --net-alias alicek106 ubuntu:16.04  
    $ docker run -it -d --name network_alias_container3 \   
        --net mybridge --net-alias alicek106 ubuntu:16.04  
    $ docker inspect network_alias_container1(2 또는 3) | grep IPAddress \  
        "SecondaryIPAddress": null, "IPAddress": "", "IPAddress": "172.18.0.3",  ;IP 할당은 RR방식  
    $ docker run -it --name network_alias_ping --net mybridge ubuntu:16.04  ;별도의 컨테이너 생성  
    root@60f13cc434:~# ping -c 1 alicek106  ;ping을 날려본다.  
    => 컨테이너 3개의 IP로 각각 ping이 전송되는 것을 확인할 수 있다.  
  
***

## 3. 이미지 관리   
### 3.1 hub/로컬에서 이미지 찾기   
    $ docker search ubuntu  
    $ docker images  
### 3.2 이미지 생성   
    $ docker run -it --name commit_test ubuntu:16.04   
    root@60f13cc434:~# echo test_first! >> first.txt  
    $ docker commit -a "Y. Kim"(저자) -m "My first image" commit_test commit_test:first  
        sha256:fagfabnfdp4r2p3effdf09330934eer...  ;로컬에 이미지 생성($docker images로 확인가능)  
### 3.3 이미지 이름 변경   
    $ docker tag commit_test:first commit_test:second   
### 3.4 이미지 삭제   
    $ docker stop commit_test && docker rm commit_test  
    $ docker rmi commit_test:second    
### 3.5 이미지를 파일로 만들기 / 다시 로드하기      
    $ docker save -o ubuntu_16_04.tar ubuntu:16.04  ;컨테이너의 설정정보를 포함한 모든 데이터  
    $ docker load -i ubuntu_16_04.tar   
    $ docker export -o ubuntu_16_04.tar ubuntu:16.04  ;detached 모드 등 컨테이너 설정정보는 제외  
    $ docker import -i ubuntu_16_04.tar   
### 3.6 이미지 배포 : 도커 허브 또는 이미지 파일 전송   
    $ docker login  ;도커 허브에 로그인  
    $ docker push ubuntu:16.04   
  
***

## 4. 그래픽 포워딩(X11 Forwarding)   
### 4.1 docker를 이용한 ROS의 rqt 시현하기  
  * 참조 : http://wiki.ros.org/docker/Tutorials/GUI  
```
$ docker run -it --user=root(또는 $USER) --env="DISPLAY" \    
    --volume="/etc/group:/etc/group:ro" \    
    --volume="/etc/passwd:/etc/passwd:ro" \    
    --volume="/etc/shadow:/etc/shadow:ro" \    
    --volume="/etc/sudoers.d:/etc/sudoers.d:ro" \    
    --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \    
    osrf/ros:indigo-desktop-full rqt  
또는     
$ docker run -it --rm --name ros_1 --user=root --env="DISPLAY" --volume="/etc/group:/etc/group:ro" --volume="/etc/passwd:/etc/passwd:ro" --volume="/etc/shadow:/etc/shadow:ro" --volume="/etc/sudoers.d:/etc/sudoers.d:ro" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" ros /bin/bash  
```    