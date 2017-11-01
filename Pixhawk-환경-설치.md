# 1. Ubuntu 16.04를 설치

# 2. Ubuntu에 ROS kinetic 설치

  * 주요 참고사이트
    - DCU Labs 자료실의 ROS indego 설치(http://www.modulabs.co.kr/board_GDCH80/1562)
    - Dronecode Toolchain Installation > Ubuntu/Debian Linux > ROS/Gazebo

##   2.1 Setup your sources.list
      sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
 
##   2.2 Setup your key
###       sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net --recv-key 0xB01FA116

  2.3 Installation
      sudo apt-get update
      sudo apt-get upgrade
      sudo apt-get install ros-kinetic-desktop-full 

  2.4 Initialize rosdep
      sudo rosdep init
      rosdep update
 
  2.5 Setup environment variables
      echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
      source ~/.bashrc

  2.6 Get rosinstall
      sudo apt-get install python-rosinstall
 
  2.7 Make workspace for ROS
      mkdir -p ~/catkin_ws/src
      cd ~/catkin_ws/src

  2.8 Install dependencies
      sudo apt-get install python-wstool python-rosinstall-generator python-catkin-tools -y
      catkin_init_workspace
 
  2.9 Initialize wstool
      wstool init ~/catkin_ws/src

  2.10 Build MAVROS

    2.10.1 Get source (upstream - released)
           rosinstall_generator --upstream mavros | tee /tmp/mavros.rosinstall

    2.10.2 Get latest released mavlink package
           rosinstall_generator mavlink | tee -a /tmp/mavros.rosinstall

    2.10.3 Setup workspace & install deps
           wstool merge -t src /tmp/mavros.rosinstall
           wstool update -t src
           rosdep install --from-paths src --ignore-src --rosdistro kinetic -y

  2.11 Build
       catkin build

  2.12 Re-source environment to reflect new packages/build environment
       echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
       source ~/.bashrc

  2.13 test
       roscore 
***

***

***
