### 1. 환경설정  
    - docker 또는 nvidia-docker 2 설치는 nvidia-docker 2 설치 참조  
  
  
### 2. 텐서플로 이미지를 이용한 Jupyter notebook 사용 설정  
  
    2.1 텐서플로의 docker image를 가져온다.  
        > docker search tensorflow  
        > docker pull tensorflow/tensorflow  
            * included libraries : numpy, matplotlib, Scipypandas, tensorflow, jupyter notebook  
  
    2.2 docker container를 실행시킨다.   
        > docker run -it --rm --name RL1 -p 8888:8888 -v /home/pineland/jupyter:/jupyter \   
            tensorflow/tensorflow:latest /bin/bash  
  
    (option)2.2-1 docker를 통한 jupyter notebook과 "tensorboard를 같이" 띄울 경우   
        > docker run -it -p 8888:8888 **-p 6006:6006** -v /home/pineland/jupyter:/jupyter \  
            tensorflow/tensorflow:latest /bin/bash  
        $root@aee64b31fab3:/# tensorboard --logdir=./log  
  
    2.3 jupyter에 python3 kernel를 추가한다. 
        $root@aee64b31fab3:/# apt-get update  
        $root@aee64b31fab3:/# apt-get install python3-pip -y  
        $root@aee64b31fab3:/# pip3 install --upgrade pip  
        $root@aee64b31fab3:/# python3 -m pip install ipykernel  
        $root@aee64b31fab3:/# python3 -m ipykernel install --user  

    (option) 필요시, 재시작한다.  
  
    2.4. jupyter notebook을 실행시킨다.  
        $root@aee64b31fab3:/# jupyter notebook --allow-root  
            http://127.0.0.0:8888/?token=~~~~~~~  
            - 실행된 명령어 아래에 토큰값이 뜬다. 토큰값은 최초에만 입력하면 된다.  
  
### 3. 강화학습  
    3.1 필요한 라이브러리 설치
        $root@aee64b31fab3:/# pip3 install tensorflow(or tensorflow-gpu) keras keras-rl gym ipywidgets h5py  
        <- jupyter notebook 상에서 '!'를 붙여서 실행 가능  
            - Includes:  
                * Basics: NumPy, Pandas, Scipy, Jupyter, Matplotlib  
                * Deep Learning: TensorFlow, Keras  
                * Reinforcement Learning: Keras-RL  
                * Environments: AI Gym   
                * Others: ipywidgets, h5py  