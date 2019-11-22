**LD F6,34(R2)**  
R2 레지스터에서 값을 가져온 후 34를 더하고, 더한 결과 값을 메모리 접근하여 읽어 들이는데 사용한다.  
해당 메모리에서 주소 값을 읽어 들어 R6 레지스터에 값을 넣는다.  
  
**BEQ R1,R2,Label**  
레지스터 R1, R2의 값을 비교해서 값이 동일하면 명령어 라벨 `Label`로 이동한다.  
값이 다르면 다음 명령어로 이동한다.  
  
**BEN R1,R2,Label**  
레지스터 R1, R2의 값을 비교해서 값이 **다르면* 명령어 라벨 `Label`로 이동한다.  
값이 같으면 다음 명령어로 이동한다.  
  
**LOAD R3=0(R6)**  
R6 레지스터에 저장된 값을 읽어들여 0을 더하고, 더한 값을 주소로 사용하여 값을 읽어 들인다.  
그 값을 레지스터 R3에 저장한다. (LD랑 유사한 듯?)  
  
**STORE R4->0(R7)**  
R7 레지스터에 저장된 값을 읽어들여 0을 더하고, 더한 값을 주소로 사용하여 해당 주소에 레지스터 R4에 저장된 값을 넣는다.  
(Load랑 차이 주의. R4에 '주소에 해당하는 값'을 넣는 것이 아니라, R4에 저장된 값을 '계산된 주소 값'에 넣는다.)
  
![img](https://lh5.ggpht.com/sCHg_Mst3nXSW2RyZaApnJMYo3U9VFyhurkVyZfhRpiG32C3ozvq3Roojh7N6rUkwj-AymXozf7eBpXBG3Wt=s0#w=1250&h=703)  
  
---
[Reference]  
https://classroom.udacity.com/courses/ud219/lessons/971238956/concepts/9613391390923