Cockpit: 서버 계정 생성 / 관리용 툴     

- [cockpit server 소개](https://cockpit-project.org/)

# Cockpit 실행방법

```bash
$ systemctl start cockpit.socket
$ systemctl enable cockpit.socket
```

브라우저에서 접속
```bash
localhost:9090
```

9090이 기본포트이므로, ssh 연결할때 아래와같이 포트포워딩
```bash
$ ssh -L 9090:localhost:9090 [id]@[ip] -p [port]
```

해당 process를 kill하지 않으면 재부팅하기 전까지는 계속 돌아갑니다. (실행 명령어를 다시 실행하지 않아도, 연결만 되어있으면 localhost:9090으로 접속 가능함)   


---
# 사용 가이드

[새 사용자 추가]
1) 계정 생성
터미널에서 계정 생성 (cockpit 내에서 account를 생성할 경우 사용시 제한 발생)
```bash
$ sudo adduser [First name].[Last name]
```
위의 형식으로 했을경우 아래와 같이 경고 메세지가 뜰 수 있습니다.   
'.' 가 들어가 있는 ID는 강제 옵션을 줘야 생성되는 경우 존재   

```
adduser: Please enter a username matching ther regular expression configured

via the NAME_REGEX[_SYSTEM} configuration variable. Use the '--force-badname'

option to relax this check or reconfigure NAME_REGEX.
```

아래와 같이 입력하시면 됩니다.   
```bash
$ sudo adduser [First name].[Last name] --force-badname
```





2) 사용자별 폴더 생성 : 접속시 여기로 리다이렉트됨]

```
$ cd /home
$ sudo mkdir [First name].[Last name]   
```




3) sudo 권한 주는법 (필요할 시)
```
$ sudo usermod -aG sudo [id]
```