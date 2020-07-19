pip.conf 파일에 미러 서버가 미설정 되어있는 문제입니다.     
아래 command를 치시면 해결됩니다.     
ubuntu 계정의 pip.conf 에 있는 정상적인 미러 서버를 copy하는 command입니다.   
```bash
$ cp -r /home/ubuntu/.pip  /home/[username]
```

예시  
```
$ cp -r /home/ubuntu/.pip  /home/david.kim
```  