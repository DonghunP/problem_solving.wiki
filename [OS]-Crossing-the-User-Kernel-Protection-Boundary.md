```sh
Because context switches will swap the data/addresses currently in cache,
the performance of applications can benefit or suffer based on how a context switch
changes what is in cache at the time they are accessing it.
```   
   
--> 문맥교환은 현재 캐시에 있는 데이터/주소를 교환하기 때문에, 문맥교환이 캐시에 접근할 때 어떻게 변화시키느냐에 따라  
 어플리케이션 성능이 다라질 수 있다.  
  
```sh
A cache would be considered hot (fire) if an application is accessing the cache
when it contains the data/addresses it needs.
```  
--> 캐시 안에 어플리케이션이 필요한 데이터/주소가 있는 경우 캐시는 'Hot'으로 표현될 수 있다.    
  
```sh
Likewise, a cache would be considered cold (ice) if an application is 
accessing the cache when it does not contain the data/addresses it needs
 -- forcing it to retrieve data/addresses from main memory.
```  
--> 캐시 안에 어플리케이션이 필요로 하는 데이터/주소가 없는 경우 캐시는 'Cold'로 표현될 수 있다.   
이때는 메인 메모리 안에서 데이터/주소를 검색해야 한다.  