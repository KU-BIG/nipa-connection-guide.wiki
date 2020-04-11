# 서버 계정 생성, pyenv 설치까지 완료하기

1) 계정생성     
계정 만들기   
```
$ sudo adduser --force-badname [username]
pw: 초기값
```
Enter the new value, or press ENTER for the default: default 값으로 놓기      

계정에 sudo 권한 부여
```
$ sudo adduser [username] sudo
```


2) 새로 생성한 계정으로 변경
```
$ sudo su [username]
$ cd /home/[username]
```

3) pyenv 설치
```
$ sudo chmod +x /setup.sh
$ sudo chmod -R 777 /home/[username]
$ /setup.sh [username] [사용할 파이썬 버전]
```

예시
```
$ /setup.sh usr.test4 3.6.5
```

4) virtualenv 실행 확인
```
$ export PATH="~/.pyenv/bin:$PATH"
$ eval "$(pyenv init -)"
$ pyenv activate kubig-venv
```

kubig-venv 라는 이름으로 virtual env 실행됨   

예시
```
(kubig-venv) [username]@서버이름:~$
```
과 같이 뜨면 성공적으로 실행된 것임

4) sudo 권한 해제   

virtualenv 실행 환경에서 벗어나기
```
$ pyenv deactivate
```

Ctrl+D를 눌러서 [username] 계정에서 본인(admin) 계정으로 돌아가기   


그 후 sudo 권한 해제
```
$ sudo deluser [username] sudo
```
