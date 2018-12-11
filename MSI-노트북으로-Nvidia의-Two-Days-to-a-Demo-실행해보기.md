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
   - Boot mode : UEFI  
   - disable Secure Boot  
   - Boot 모드 : UEFI  
   - Booting sequence 변경 : USB 부팅매체를 앞쪽으로 조정  
  
## (option)1.4 부팅 메뉴에서 nomodeset 설정  
   1.4.1 우분트 설치 옵션을 선택하는 화면 진입(부팅 시작할때, 화살표를 지속 누른다)   
      - F6키를 사용하여 nomodeset을 지정  
      - F6키가 안나타나면, 'e'를 누른 다음, 텍스트의 quiet splash를 찾아 quiet splash nomodeset으로 수정  
   1.4.2 F10키를 눌러 부팅 메뉴로 복귀

## 1.5 우분투 설치  
   1.5.1 부팅 메뉴에서 Install Ubuntu를 선택하여 설치 시작  
   1.5.2 Partition 설정
      - 부팅영역 : efi, 570G
      - / : Primary, Beginning of this space, EXT4 journaling file system, 최소 20G 이상 (100G)  
      - /home : Primary, Beginning of this space, EXT4 journaling file system, 가용한 크기 (200G)  
      - Swap : 보통 장착 메모리 크기 (16G)  
      - 부팅영역을 Window Boot manager으로 설정  
   
## 1.6 부팅 USB 제거 && CMOS의 Boot loader 조정  
   - CMOS의 Boot 조정화면(UEFI Hard Disk Drive BBS Priorities)에서 순위 조정 : 1. Ubuntu   2. Window boot manager  
  
## 1.7 Login loop 문제 해결하기  
   1.7.1 부팅 메뉴(Grub)에서 "Advance Options for Ubuntu" 선택  
   1.7.2 "failsafeX" 선택을 통한 Disable graphic card  
   1.7.3 resume(Resume normal boot) 선택을 통한 normal boot  
   1.7.4 우분투에 로그인한 후, 인터넷이 연결된 상태에서 터미널을 하나 열어서(ctrl+alt+T) Nvidia Driver 설치
         sudo apt-get install --reinstall ca-certificates  
         sudo apt-get update  
         sudo apt purge 'nvidia.*'  
         sudo add-apt-repository ppa:graphics-drivers/ppa  
         sudo apt update  
         sudo apt-get install nvidia-375  
         reboot  
  