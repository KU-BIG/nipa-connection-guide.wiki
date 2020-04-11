# 서버 계정 생성, pyenv 설치까지 완료하기

1) 계정생성   
계정 생성 후 server administrator 권한 부여 (sudo 커맨드 실행 가능)
```
$ sudo adduser [username]
$ sudo useradd -m -G sudo [username]
pw: Kub1gkorea!
```
Enter the new value, or press ENTER for the default: default 값으로 놓기   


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

kubig-venv 라는 이름으로 virtual env 실행됨   
pyenv activate kubig-venv로 실행 가능

   
**virtualenv 실행되었는지 확인하기**

예시
```
(kubig-venv) [username]@서버이름:~$
```
과 같이 뜨면 성공적으로 실행된 것임

4) sudo 권한 해제
```
sudo deluser [username] sudo
```
