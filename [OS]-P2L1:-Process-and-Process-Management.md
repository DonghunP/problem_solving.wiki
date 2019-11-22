### Virtual Address
프로세스 P1, P2는 **동일한 가상 주소 공간**을 가진다. 프로세스는 동일한 가상 주소를 공유하지만, OS는 다른 Physical Memory로 매핑한다.(quiz1)
  
### PCB(Process Control Block)  
PCB(Process Control Block)는 OS가 관리하는 모든 프로세스를 가지고 있는 공간이다. 프로세스가 생성되면 만들어진다.  
몇몇 공간은 프로세스 상태(State) 변경되면 업데이트 된다.   
  
### Context Switch
문맥교환은 CPU로 하여금 하나의 프로세스 문맥에서 다른 프로세스 문맥으로 전환하는 행위이다.  
  
캐시가 Hot하다는 뜻은 대부분의 프로세스 데이터가 캐시안에 있어 프로세스의 동작이 최선(best)인 상태를 뜻한다.  
하지만, 캐시가 Hot할 지라도 '우선순위가 높은 프로세스가 있는 경우' 혹은 '해당 프로세스의 TimeShare가 끝이 났을 경우' 문맥교환을 해야 한다(quiz2).  
  
### Process State  
CPU는 프로세스가 Ready와 Running상태 일때 실행 시킬 수 있다. Running 상태는 이미 프로세스를 실행 시키고 있는 상황이고, 프로세스가 Ready 상태이면 CPU가 실행 시킬 수 있다. OS 스케쥴러가 CPU에 해당 프로세스를 스케쥴링 해주기를 기다리고 있는 상태이다.  
프로세스가 CPU에 스케쥴링 되면, 프로세스는 프로그램 카운터에 의해 포인트 된 첫 명령어 부터 실행을 이어간다.  
  
![img](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/images/Chapter3/3_02_ProcessState.jpg)
  
### Process Creation  
fork는 부모 PCB를 자식 PCB로 복사하는 행위이다. 자식은 fork된 이후 실행 명령을 이어간다.  
exec는 
  
유닉스 기반에서 `init`가 시스템 부팅이 일어난 후 처음 시작되는 프로세스이다.  
안드로이드 기반에서 OS는 `Zygote`를 새로운 앱이 생성 될 때 마다 fork한다.  
따라서 `init`와 `Zygote`가 각각의 os에서 부터 부모 프로세스라 불릴 수 있다.  
  
### Scheduler  
OS must be able to...
**preempt** == interrupt and save current context  
**schedule** == run scheduler to choose next process  
**dispatch** == dispatch process on to the CPU & switch into its context   
It should minimize the amount of time that it takes to perform these tasks!!  
  
  
     
---
https://classroom.udacity.com/courses/ud923/lessons/2967618567/concepts/29774386000923  
https://classroom.udacity.com/courses/ud923/lessons/2967618567/concepts/29638986030923  
https://classroom.udacity.com/courses/ud923/lessons/2967618567/concepts/29638986080923