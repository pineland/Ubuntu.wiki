* reference site : https://developer.nvidia.com/embedded/twodaystoademo  
  
# 1. 기존 윈도우10이 설치된 MSI notebook(GS73VR 7RF stealth, with Nvidia gtx1060)에서의 Ubuntu 16.04 LTS 설치하여 멀티부팅  
* 참고사이트 : https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/  
## 1.1 Ubuntu 16.04 download  
  - 우분투 공식 사이트(http://releases.ubuntu.com/16.04/) 에서 64비트버전의 ubuntu-16.04.5-desktop-amd64.iso 다운로드  
  
## 1.2 Ubuntu 부팅 usb(4G 이상 필요) 만들기  
   i) Manual하기 부팅 USB 만들기  
       1.2.1 USB format  
       1.2.2 ISO 압축 풀기  
       1.2.3 USB에 복사  
   ii) USB installer Utility를 사용하여 부팅 USB 만들기 : Utility 안내에 따라 입력 설정 && 시작(굽기)  
  
## 1.3 부팅 USB 꽂기 && CMOS 설정변경  
   - Fast Boot : disable  
   - Boot mode : UEFI  
   - Booting sequence 변경 : USB 부팅매체를 앞쪽으로 조정  
   - disable Secure Boot  
   - Boot 모드 : UEFI  
  
## 1.4 부팅 메뉴에서 nomodeset 설정  
   1.4.1 우분트 설치 옵션을 선택하는 화면 진입(부팅 시작할때, 화살표를 지속 누른다)   
      - F6키를 사용하여 nomodeset을 지정  
      - F6키가 안나타나면, 'e'를 누른 다음, 텍스트의 quiet splash를 찾아 quiet splash nomodeset으로 수정  
   1.4.2 F10키를 눌러 부팅 메뉴로 복귀

## 1.5 우분투 설치  
   1.5.1 부팅 메뉴에서 Install Ubuntu를 선택하여 설치 시작  
   1.5.2 Partition 설정
      - / : Primary, Beginning of this space, EXT4 journaling file system, 최소 20G 이상 (100G)  
      - /home : Primary, Beginning of this space, EXT4 journaling file system, 가용한 크기 (200G)  
      - Swap : 보통 장착 메모리 크기 (16G)  
      - 부팅영역을 Window Boot manager으로 설정  
   
## 1.6 부팅 USB 제거 && CMOS의 Boot loader 조정  
   - CMOS의 Boot 조정화면(UEFI Hard Disk Drive BBS Priorities)에서 순위 조정 : 1. Ubuntu   2. Window boot manager  
  
## 1.7 Ubuntu 내에서 Nouveau 드라이버와 Nvidia GPU 충돌문제 해결하기  
   1.7.1 Install Ubuntu 화면에서 recovery 모드로 들어가 root 쉘 진입  
   1.7.2 Grub 부팅 옵션 수정(nouveau off)  ;설치 완료 후 부팅하게 되면 다시 nouveau가 작동하여 실부팅이 않됨  
     - Grub 설정하면으로 가서 recovery mode 선택&&진입  
     - sudo vi /etc/default/grub으로 편집기 열기  
       GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"  
     - 커맨드 상에서  
       sudo update-grub2  
     - 이상의 작업을 마친후, Ctrl+D를 눌러 Recovery Menu로 가서 Resume normal booting 선택  
  
## 1.8 Nvidia graphic driver 설치  
  1.8.1 테더링을 통한 인터넷 네트워크 연결  
  1.8.2 Add the Official Graphic Cards PPA  
    - 터미널(Ctrl+Alt+T) 열기  
    - sudo add-apt-repository ppa:graphics-drivers/ppa  
    - sudo apt-get update  
  1.8.3 Leave the X server  
    Press Ctrl+Alt+F1. it should give you a black screen asking you to log in.  
  1.8.4 After logging in, shut down the x-server.  
    sudo service lightdm stop    
  1.8.5 Install Nvidia driver.    
    sudo apt-get install nvidia-375  
    ; Check which Nvidia Driver Version is the latest: Go to https://www.geforce.com/drivers and pick your GPU, check which one is the non-beta. Today the version is 390. However, to avoid the problem of login loop, 375 version is selected.   
  1.8.6 Reboot your PC.  
    sudo reboot  
  