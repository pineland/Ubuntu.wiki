* reference site : https://developer.nvidia.com/embedded/twodaystoademo  
  
# 1. MSI notebook(GS73VR 7RF stealth, with Nvidia gtx1060)에서의 Ubuntu 16.04 LTS 설치  
## 1.1 Ubuntu 16.04 download  
  - 우분투 공식 사이트(http://releases.ubuntu.com/16.04/) 에서 64비트버전의 ubuntu-16.04.5-desktop-amd64.iso 다운로드  
## 1.2 Ubuntu 부팅 usb(4G 이상 필요) 만들기  
   i) Manual하기 부팅 USB 만들기  
       1.2.1 USB format  
       1.2.2 ISO 압축 풀기  
       1.2.3 USB에 복사  
   ii) USB installer Utility를 사용하여 부팅 USB 만들기 : Utility 안내에 따라 입력 설정 && 시작(굽기)
## 1.3 CMOS 진입 && Booting sequence 바꾸기 : USB 부팅매체를 앞쪽으로 조정
## 1.4 부팅 시작 && grub 설치화면이 나타나면 순서대로 설치
   - HDD(100G, /), Swap(20G, 최소 메모리 크기만큼 잡아줘야 함)
   - 부팅영역을 Window Boot Manager으로 설정
## 1.5 CMOS 진입 && Boot 조정화면에서 부트매니저 우선순위 조정 : Window boot manager -> Ubuntu grub
## 1.6 grub의 메뉴 중에 recovery mode로 진입


## 1.10 Nvidia graphic driver 설치
  1.10.1 Add the Official Graphic Cards PPA
    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt-get update
    ; Check which Nvidia Driver Version is the latest: Go to https://www.geforce.com/drivers and pick your GPU, check which one is the non-beta. Today the version is 390.
  1.10.2 Leave the X server
    Press Ctrl+Alt+F1. it should give you a black screen asking you to log in. 
    After logging in, shut down the x-server with
  1.10.3 Install Nvidia driver
    sudo service lightdm stop
    sudo apt-get install nvidia-390
  1.10.4 Reboot your PC
    sudo reboot