# Anaconda 개발환경 세팅  
pyenv로 개발환경 세팅을 시도하였지만 cudnn, cuda, tensorflow version 충돌 문제로 conda 환경으로 변경하였습니다.   



참고한 사이트: [Anaconda 설치하기](https://www.linuxhelp.com/how-to-install-python-anaconda-in-ubuntu-16-04)

### 0. 계정생성, user 폴더로 가기
```
$ sudo adduser --force-badname [username]
$ cd /home/[username]
$ sudo su [username]  // 계정 변경
```
계정 미변경시 permission denied가 됩니다.    
conda가 설치된 계정이어야만 그 계정 directory의 conda environment에 접근 가능합니다.   
반드시 conda를 설치하길 희망하는 계정으로 변경 후 설치를 하셔야 합니다.   


### 1. Download the installer  
```
$ wget https://repo.continuum.io/archive/Anaconda3-5.0.0.1-Linux-x86_64.sh
``` 

### 2. run the installer   
```
$ sh Anaconda3-5.0.0.1-Linux-x86_64.sh
```
이 때 licence term accept를 하고 **PATH 'yes'로 하기** 
```
// accept license term
Do you accept the license terms? [yes|no]
[no] > > > 
Please answer ' yes'  or ' no' :' 
> > >  yes

// path yes로 설정
Do you wish the installer to prepend the Anaconda3 install location
to PATH in your /root/.bashrc ? [yes|no]
[no] > > >  yes
```

### 3. 설치 확인   
설치 확인 원한다면 **터미널 껐다 킨 후** 다시 재접속해서 확인. (생략 가능)  
PATH yes로 미설정 시 conda command 인식 불가능   
```
[conda 설치 계정]@[서버 이름]:~/anaconda3 $conda list
```
설치된 패키지가 나열되면 성공적으로 설치 완료입니다.

### 4. conda 가상환경 생성
```
$ conda create -n kubig-venv
```


### 5. 가상환경 진입
```
>>> source activate kubig-venv
```