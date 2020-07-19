## 0. 계정 관련   
아래의 [username], [ip], [port]느 본 가이드에 포함되어 있지 않으며, 개별적으로 공지될 예정입니다.

## 1. Windows

### 1-1. Windows10
- Window10의 경우 Window OpenSSH Client 사용
- [Window OpenSSH Client 사용하기](https://archwin.net/402)   

**접속방법**
1. cmd 실행
2. ssh 접속

cmd를 실행하시면 아래와 같이 입력하시면 됩니다.   
```
ssh -L [포트포워딩할 포트1]:localhost:[포트포워딩할 포트1] -L [포트포워딩할 포트2]:localhost:[포트포워딩할 포트2] [username]@[ip] -p [port]
```


또는  
```bash
ssh -L [포트포워딩할 포트1]:localhost:[포트포워딩할 포트1] [username]@[ip] -p [port]
```

포트포워딩할 포트 개수는 본인이 원하시는 개수로 선택하시면 됩니다.   
본인이 jupyter lab 브라우저 한 개만 여실 경우에는 [포트포워딩할 포트1]만 입력하셔도 됩니다.    
본인이 jupyter lab, tensorboard 2개의 브라우저를 여실 경우에는 [포트포워딩할 포트1], [포트포워딩할 포트2] 두 개를 입력하시면 됩니다.   
만약 더 필요하시다 하면 그 이상으로 사용하시면 됩니다.   

[포트포워딩 할 포트]로는 본인이 원하시는 임의의 4-5자리 숫자를 입력하시면 됩니다. ex) 2456, 84322     
주의사항: [포트포워딩 할 포트]가 0으로 시작되지 않도록 주의해주세요. 주피터랩 연결 시 문제가 발생합니다. ex) 01234   
후에 jupyter lab 연결할 때와 같이 브라우저에서 열어야 하는 프로그램이 있을 경우 브라우저에 

```
localhost:[포트포워딩할 포트]
```
를 입력하시면 됩니다.


예시: 
```
C:\Users\starl>ssh -L 1234:localhost:1234 -L 5678:localhost:5678 user@12.34.56.789 -p 12345
```

```
localhost:1234
```
        
        

 
성공적으로 마치면 아래와 같이 password를 입력하라고 뜹니다.

       [username]@[ip]'s password:    
       
password를 입력하시면 됩니다. (입력하는 비밀번호는 화면상에 나타나지 않습니다.)   


성공적이면 아래와 같은 화면이 뜹니다.   

![nipa_success](https://user-images.githubusercontent.com/49232148/78502609-ee030400-779c-11ea-9ee8-0369dd27f685.png)


### 1-2. Other Windows Version  
- 다른 Window 버전의 경우putty사용
- [Putty 다운로드](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

 
 
**PuTTY 다운로드**    

본인의 PC 사양에 맞는 PuTTY 버전을 설치    


**PuTTY 실행**   

putty.exe 실행하기    
![putty](https://user-images.githubusercontent.com/49232148/78502825-01629f00-779e-11ea-879e-63857a84a558.png)


**PuTTY terminal 접속** 


        login as: [username]   
        [username]u@[ip]'s password: GPU 서버 암호 입력하기 (입력하는 비밀번호는 화면상에 나타나지 않음)   



---

