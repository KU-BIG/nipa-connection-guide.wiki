NIPA지원 서버의 초기 nvidia driver의 버전은 418.67으로 다른 버전으로 설치하거나 변경 시 기존에 잘 잡던 CUDA 10.1을 잡지 못하는 현상이 발생합니다.

nvidia-smi커맨드 실행 시, 상단에 CUDA Version: N/A로 나울 경우 잘못 설치한 패키지들을 삭제한 후 nvidia driver를 418.67버전으로 재설치 해야 합니다.

아래의 목록은 과거 오류가 발생했을 때 잘못 설치되어있던 패키지들입니다.

```
libnvidia-container-tools
libnvidia-containerl:amd64
nvidia-384
nvidia-410
nvidia-418
nvidia-container-toolkit
nvidia-opencl-dev:amd64
nvidia-opencl-icd-384
nvidia-opencl-icd-410
nvidia-opencl-icd-418

```

