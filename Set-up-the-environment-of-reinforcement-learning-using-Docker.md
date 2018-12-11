## 1. install docker  
  
## 2. Pull a docker image from docker hub repository  
  > docker search tensorflow  
  > docker pull tensorflow/tensorflow  

## 3. Run a docker image  
  > docker run -it -p 8888:8888 -v /home/pineland/jupyter:/jupyter tensorflow/tensorflow:latest /bin/bash  

## 4. Execute the jupyter notebook 
  > jupyter notebook --allow-root --NotebookApp.token=''  
  > http://127.0.0.1:8888/?token=~~~~~~~  (토큰은 docker 실행할 때의 값을 복사하여 최초에만 입력)