### 1. docker hub 또는 local(PC 내)에서 ros 이미지 불러와서 실행하기  
    $ docker run -it -p 113311:113311 --rm --name ros_1 --user=root --env="DISPLAY" \  
        --volume="/etc/group:/etc/group:ro" --volume="/etc/passwd:/etc/passwd:ro" \  
        --volume="/etc/shadow:/etc/shadow:ro" --volume="/etc/sudoers.d:/etc/sudoers.d:ro" \  
        --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" ros /bin/bash  
