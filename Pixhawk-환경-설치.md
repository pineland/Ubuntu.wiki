# 1. Ubuntu 16.04를 설치
1.1 usb에 부팅 installer를 설치하여 부팅디스크를 만든다.  
1.2 노트북 cmos에 usb로 부팅이 우선되도록 설정한다.  
1.3 usb로 부팅하여 ubuntu 설치화면이 올라오면 순서에 따라 설치한다. (english 버전 설치, 키보드는 101/103키 호환으로 설정)  

# 2. Ubuntu에 ROS kinetic 설치

  * 주요 참고사이트
    - DCU Labs 자료실의 ROS indego 설치(http://www.modulabs.co.kr/board_GDCH80/1562)  
    - Dronecode Toolchain Installation > Ubuntu/Debian Linux > ROS/Gazebo  

## 2.1 Setup your sources.list
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
 
## 2.2 Setup your key
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net --recv-key 0xB01FA116

## 2.3 Installation
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install ros-kinetic-desktop-full 

## 2.4 Initialize rosdep  
      sudo rosdep init  
      rosdep update  
 
## 2.5 Setup environment variables  
      echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc  
      source ~/.bashrc  

## 2.6 Get rosinstall
      sudo apt-get install python-rosinstall  
 
## 2.7 Make workspace for ROS
      mkdir -p ~/catkin_ws/src
      cd ~/catkin_ws/src

## 2.8 Install dependencies  
      sudo apt-get install python-wstool python-rosinstall-generator python-catkin-tools -y  
      catkin_init_workspace  
 
## 2.9 Initialize wstool
      wstool init ~/catkin_ws/src

## 2.10 Build MAVROS

### 2.10.1 Get source (upstream - released)
rosinstall_generator --upstream mavros | tee /tmp/mavros.rosinstall

### 2.10.2 Get latest released mavlink package
rosinstall_generator mavlink | tee -a /tmp/mavros.rosinstall

### 2.10.3 Setup workspace & install deps
wstool merge -t src /tmp/mavros.rosinstall  
wstool update -t src  
rosdep install --from-paths src --ignore-src --rosdistro kinetic -y  

## 2.11 Build
catkin build

## 2.12 Re-source environment to reflect new packages/build environment
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc  
source ~/.bashrc

## 2.13 test
roscore  

<result>
... logging to /home/pineland/.ros/log/4f87d8b4-bf11-11e7-94db-104a7d023ef1/roslaunch-pineland-14ZD950-GX5WK-547.log  
Checking log directory for disk usage. This may take awhile.  
Press Ctrl-C to interrupt  
Done checking log file disk usage. Usage is <1GB.  
  
started roslaunch server http://pineland-14ZD950-GX5WK:43457/  
ros_comm version 1.12.7  
  
  
SUMMARY  
========  
  
PARAMETERS  
 * /rosdistro: kinetic  
 * /rosversion: 1.12.7  
  
NODES  
  
auto-starting new master  
process[master]: started with pid [559]  
ROS_MASTER_URI=http://pineland-14ZD950-GX5WK:11311/  
  
setting /run_id to 4f87d8b4-bf11-11e7-94db-104a7d023ef1  
process[rosout-1]: started with pid [572]  
started core service [/rosout]  