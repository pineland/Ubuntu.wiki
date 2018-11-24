* reference site : https://developer.nvidia.com/embedded/twodaystoademo  
  
# 1. MSI notebook(GS73VR 7RF stealth, with Nvidia gtx1060)에서의 Ubuntu 16.04 LTS 설치  
* 참고사이트 : https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/  
## 1.1 Ubuntu 16.04 download  
  - 우분투 공식 사이트(http://releases.ubuntu.com/16.04/) 에서 64비트버전의 ubuntu-16.04.5-desktop-amd64.iso 다운로드  
  
## 1.2 Ubuntu 부팅 usb(4G 이상 필요) 만들기  
   i) Manual하기 부팅 USB 만들기  
       1.2.1 USB format  
       1.2.2 ISO 압축 풀기  
       1.2.3 USB에 복사  
   ii) USB installer Utility를 사용하여 부팅 USB 만들기 : Utility 안내에 따라 입력 설정 && 시작(굽기)  
  
## 1.3 CMOS 설정변경  
   - disable Secure Boot  
   - Boot 모드 변경 : UEFI -> Legacy  
   - Booting sequence 변경 : USB 부팅매체를 앞쪽으로 조정  
  
## 1.4 부팅 시작할때, 화살표를 지속 누르면 우분트 설치 옵션을 선택하는 화면 진입  
   1.4.1 F6키를 사용하여 nomodeset을 지정하고, Install Ubuntu를 선택하여 설치 시작  
grub 설치화면이 나타나면 순서대로 설치  
   - / : Primary, Beginning of this space, EXT4 journaling file system, 최소 20G 이상 (100G)  
   - /home : Primary, Beginning of this space, EXT4 journaling file system, 가용한 크기 (200G)  
   - Swap : 보통 장착 메모리 크기 (40G)  
   - 부팅영역을 Window Boot manager으로 설정  

## 1.5 부팅 USB 제거 && CMOS의 Boot loader 조정  
   - CMOS의 Boot 조정화면(UEFI Hard Disk Drive BBS Priorities)에서 부트매니저 우선순위 조정 : Window boot manager -> Ubuntu grub  
  
## 1.6 grub의 메뉴 중에 recovery mode로 진입  
  
## 1.7 Ubuntu 내에서 Nouveau 드라이버와 Nvidia GPU 충돌문제 해결하기  
   1.7.1 Install Ubuntu 화면에서 'E'를 누름  
   1.7.2 'quiet splash ---' 이 부분을 찾아서 'quiet splash nomodeset_$vt_handoff ---'로 수정  
   1.7.3 press 'F10' to reboot  
   1.7.4 Grub 부팅 옵션 수정(nouveau off)  ;설치 완료 후 부팅하게 되면 다시 nouveau가 작동하여 실부팅이 않됨  
     - Grub 설정하면으로 가서 recovery mode 선택&&진입  
     - sudo vi /etc/default/grub으로 편집기 열기  
       GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"  
     - 커맨드 상에서  
       sudo update-grub2  
     - 이상의 작업을 마친후, Recovery Menu에서 <Resume normal booting> 선택  
  
## 1.8 Nvidia graphic driver 설치  
  1.8.1 Add the Official Graphic Cards PPA  
    sudo add-apt-repository ppa:graphics-drivers/ppa  
    sudo apt-get update  
    ; Check which Nvidia Driver Version is the latest: Go to https://www.geforce.com/drivers and pick your GPU, check which one is the non-beta. Today the version is 390.  
  1.8.2 Leave the X server  
    Press Ctrl+Alt+F1. it should give you a black screen asking you to log in.  
  1.8.3 After logging in, shut down the x-server.  
    sudo service lightdm stop    
  1.8.3 Install Nvidia driver.    
    sudo apt-get install nvidia-390  
  1.8.4 Reboot your PC.  
    sudo reboot  
  
1.11 Disable UEFI Secure boot  