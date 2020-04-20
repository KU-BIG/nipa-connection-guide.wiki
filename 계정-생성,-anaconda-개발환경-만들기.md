# Anaconda 개발환경 세팅  
pyenv로 개발환경 세팅을 시도하였지만 cudnn, cuda, tensorflow version 충돌 문제로 conda 환경으로 변경하였습니다.   



참고한 사이트: [Anaconda 설치하기](https://www.linuxhelp.com/how-to-install-python-anaconda-in-ubuntu-16-04)

0. 계정생성, user 폴더로 가기
```
$ sudo adduser --force-badname [username]
$ cd /home/[username]
$ sudo su [username]  
```
계정 미변경시 permission denied가 됩니다.    
conda가 설치된 계정이어야만 그 계정 directory의 conda environment에 접근 가능합니다.   

예시: 
1. admin 계정이 condatest2라는 계정 생성
2. /home/condatest2에 anaconda 설치
3. admin 계정으로 conda 설치 시도
를 하시면 conda를 설치하고자 하는 계정과 계정 일치가 되지 않기 때문에 에러가 발생합니다.   
반드시 conda를 설치하길 희망하는 계정으로 변경 후 설치를 하셔야 합니다.


1. Download the installer  
```
$ wget https://repo.continuum.io/archive/Anaconda3-5.0.0.1-Linux-x86_64.sh
``` 

2. run the installer   
```
$ sh Anaconda3-5.0.0.1-Linux-x86_64.sh
```
이 때 licence term accept를 하고 PATH 'yes'로 하기
```
Do you accept the license terms? [yes|no]
[no] > > > 
Please answer ' yes'  or ' no' :' 
> > >  yes


Do you wish the installer to prepend the Anaconda3 install location
to PATH in your /root/.bashrc ? [yes|no]
[no] > > >  yes
```
