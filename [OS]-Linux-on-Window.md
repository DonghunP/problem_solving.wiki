`Windows Subsystem for Linux (WSL)`를 이용하면 Linux 시스템을 빌드하고 ~~실행이 가능하다~~.  
    
(Lightweight라 불리는) Linux 환경이 Window 내에서 어디 설치가 되는지는 모르겠지만, 기존의 원격(ssh)으로 리눅스 서버와 연결을하고 코드를 전송해서 빌드를 하는 번거로움은 사라졌다.  
  
### 설치방법
---

#### Linux setup: Ubuntu on WSL
1. [Install the Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)  
: 먼저 WSL for Window10을 설치한다.  
  
2. [Visual Studio setup & Linux setup](https://docs.microsoft.com/en-us/cpp/linux/download-install-and-setup-the-linux-development-workload?view=vs-2019)  
: 비주얼 스튜디오와 리눅스 Setup을 해준다.  
  
`When you are targeting WSL, there is no need to add a remote connection or configure SSH in order to build and debug. zip and rsync are required for automatic syncing of Linux headers with Visual Studio for Intellisense support. If the required applications are not already present, you can install them as follows: $ sudo apt-get install g++ gdb make rsync zip`  
: zip과 rsync는 자동으로 리눅스 헤더와 Visual Studio간에 자동 싱크를 맞추기 위해서 필요하다.  
  
3. [CMake project](https://docs.microsoft.com/en-us/cpp/linux/cmake-linux-project?view=vs-2019) or [MSBuild-based Linux project](https://docs.microsoft.com/en-us/cpp/linux/configure-a-linux-project?view=vs-2019)   
: 프로젝트 생성 시 CMake 프로젝트를 생성하거나, 리눅스 콘솔 프로젝트 둘 중에 하나를 선택하면 된다.    
  
3-1. 리눅스 콘솔 프로젝트 생성시  
`Visual Studio 2019 version 16.1:  
When targeting WSL, you can avoid the copy operations that are necessary for building and IntelliSense when targeting remote Linux systems.`  
: (원격 리눅스가 아닌) WSL을 타겟팅하면 빌드와 InterlliSence를 위한 복사 과정이 불필요하다 라고 나와있다.  
  
(참고) 현재는 x64 설정에서만 빌드가 가능하다. 윈도우 콘솔 프로그램 처럼 콘솔 창이 뜨면서 실행 결과를 출력시켜주지는 않는다.(19.11.10)
  


 