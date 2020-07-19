아래 링크를 참조하였습니다.   
- [tensorflow not imported](https://stackoverflow.com/questions/38221181/no-module-named-tensorflow-in-jupyter)
- [jupyter에서 virtualenv를 못찾을때](https://bbangko.tistory.com/7)   

jupyter lab과 tensorflow가 python을 실행하기 위한 path가 달라서 발생하는 문제입니다.   
이 경우에는 가상환경에서 나가셔서 작업하시면 해결됩니다.   

```
[username]@nipa2019-0453:~$ conda install tensorflow
[username]@nipa2019-0453:~$ jupyter lab --ip=0.0.0.0 --port=[포트포워딩한 포트] --NotebookApp.token='' --allow-root
```

이 경우에는 가상환경이 아닌 본인의 디렉토리에서 프로그램이 돌아가게 됩니다.   
아나콘다 계정은 각 계정마다 아나콘다가 따로 설치되어 있기 때문에 유저들 간의 환경변수가 꼬일 가능성이 없어 가상환경 밖에서 작업이 가능합니다.   
