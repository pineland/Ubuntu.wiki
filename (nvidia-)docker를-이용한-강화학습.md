### 1. 환경설정  
    - docker 또는 nvidia-docker 2 설치는 nvidia-docker 2 설치 참조  
  
  
### 2. 텐서플로 이용  
  
    2.1 docker image를 가져온다.  
        > docker search tensorflow  
        > docker pull tensorflow/tensorflow  
  
    2.2 docker를 통한 jupyter notebook server를 띄운다.   
        > docker run -it -p 8888:8888 -v /home/pineland/jupyter:/jupyter tensorflow/tensorflow:latest /bin/bash  
            - 실행된 명령어 아래에 토큰값이 뜬다.  

    2.3. jupyter notebook을 실행시킨다.  
        > http://0.0.0.0:8888/?token=~~~~~~~  (토큰은 위 토큰값을 최초에만 입력)  

    (option)2.2-1 docker를 통한 jupyter notebook과 **tensorboard를 같이** 띄울 경우   
        > docker run -it -p 8888:8888 **-p 6006:6006** -v /home/pineland/jupyter:/jupyter \  
            tensorflow/tensorflow:latest /bin/bash  
        $root@aee64b31fab3:/# tensorboard --logdir=./log  
  
  
### 3. 강화학습 이용  
    * 참고사이트 : https://github.com/jaimeps/docker-rl-gym  
    3.1 docker image를 가져온다.  
        > docker pull jaimeps/rl-gym  
            - Includes:  
                * Basics: NumPy, Pandas, Scipy, Jupyter, Matplotlib  
                * Deep Learning: TensorFlow, Keras  
                * Reinforcement Learning:Keras-RL, baselines, TensorForce  
                * Environments:AI Gym   
                * Others: ipywidgets, h5py  