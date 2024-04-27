# Linux Command History --
 ```shell    
    1  clear
    2  mkdir majedaar
    3  ls
    4  hello dosto
    5  echo "Heloo Dosto"
    6  echo
    7  pwd
    8  cd /
    9  ls
   10  cd bin
   11  ls
   12  clear
   13  pwd
   14  cd /home/ubuntu
   15  ls
   16  lsb_release -a
   17  whoami
   18  clear
   19  touch meri-file.txt
   20  ls
   21  ls -l
   22  mkdir zordaar
   23  ls -l
   24  touch teri-file.txt
   25  ls -l
   26  clear
   27  ls
   28  mv meri-file.txt majedaar/
   29  ls
   30  cd majedaar/
   31  l
   32  cd ..
   33  ls
   34  pwd
   35  cd majedaar
   36  pwd
   37  cd ../../
   38  clear
   39  ls
   40  cd ubuntu/majedaar/
   41  ls
   42  touch file1.txt
   43  touch file{2..10}.txt
   44  ls
   45  mkdir day{0..90}
   46  ls
   47  ls -a
   48  cd ..
   49  mkdir A/B/C/D
   50  ls
   51  clear
   52  mkdir -p A/B/C/D
   53  ls
   54  cd A
   55  LS
   56  ls
   57  cd B
   58  ls
   59  cd C
   60  l
   61  cd D/
   62  ls
   63  cd
   64  clear
   65  cd majedaar/A/B/C
   66  ls
   67  cd A/B/C
   68  cd
   69  man ls
   70  clear
   71  cd /bin
   72  ls
   73  clear
   74  man nslookup
   75  nslookup trainwithshubham.com
   76  cd
   77  clear
   78  ls
   79  cp teri-file.txt zordaar/
   80  ls
   81  cd zordaar/
   82  ls
   83  cd ..
   84  ls
   85  mv zordaar zabardast
   86  ls
   87  clear
   88  ls
   89  rm -r zabardast/
   90  ls
   91  rm majedaar/
   92  clear
   93  ls
   94  uname
   95  lsb_release -a
   96  clear
   97  history
   98  clear
   99  date
  100  pwd
  101  cd ..
  102  pwd
  103  ls
  104  useradd -m jethalal
  105  sudo useradd -m jethalal
  106  ls
  107  sudo passwd jethalal
  108  clear
  109  whoami
  110  su jethalal
  111  whoami
  112  clear
  113  ls
  114  useradd -m babitaji
  115  sudo useradd -m babitaji
  116  ls
  117  su babitaji
  118  sudo passwd babitaji
  119  su babitaji
  120  whoami
  121  cd ubuntu/
  122  ls
  123  cat teri-file.txt
  124  clear
  125  ls
  126  touch devops.txt
  127  ls
  128  vim devops.txt
  129  head devops.txt
  130  head devops.txt -3
  131  head devops.txt -n 3
  132  head devops.txt -n 2
  133  tail devops.txt
  134  tail devops.txt -n 2
  135  clear
  136  ls
  137  clear
  138  ls
  139  cd .ssh
  140  ls
  141  hostname
  142  sudo ssh -i id_rsa ubuntu@ec2-3-143-219-60.us-east-2.compute.amazonaws.com
  143  clear
  144  hoatname
  145  hostname
  146  cd
  147  clear
  148  ls
  149  ls -l
  150  chmod 640 devops.txt
  151  ls -l
  152  clear
  153  ls -ls
  154  chgrp devops majedaar
  155  sudo chgrp devops majedaar/
  156  ls -l
  157  clear
  158  lsb_release -a
  159  sudo apt-get update
  160  sudo apt-get upgrade
  161  clear
  162  sudo apt-get install nginx
  163  sudo apt remove nginx
  164  sudo apt-get install nginx
  165  clear
  166  systemctl status nginx
  167  clear
  168  systemctl status docker
  169  systemctl status nginx
  170  clear
  171  systemctl stop nginx
  172  sudo systemctl stop nginx
  173  systemctl status nginx
  174  sudo systemctl start nginx
  175  systemctl status nginx
  176  clear
  177  service nginx status
  178  q
  179  clear
  180  sudo systemctl enable nginx
  181  ls
  182  vim teri-file.txt
  183  cat teri-file.txt
  184  cd
  185  cd ..
  186  ls
  187  grep -r devops /
  188  clear
  189  grep -r devops ubuntu/
  190  clear
  191  grep -r DevOps ubuntu/teri-file.txt
  192  grep -r devops ubuntu/teri-file.txt
  193  grep -r DevOps ubuntu/teri-file.txt
  194  grep -ir DevOps ubuntu/teri-file.txt
  195  pwd
  196  cd /
  197  ls
  198  grep -ir DevOps ubuntu/teri-file.txt
  199  grep -ir DevOps /home/ubuntu/teri-file.txt
  200  clear
  201  ps
  202  cat /etc/passwd
  203  clear
  204  cat /etc/passwd | grep babitaji
  205  top
  206  clera
  207  clear
  208  top | grep ubuntu
  209  clera
  210  clear
  211  grep ubuntu
  212  cat /etc/group
  213  clear
  214  cat /etc/group | grep devops
  215  cat /etc/group | grep tester
  216  cd /home/ubuntu/
  217  clear
  218  cat /etc/group | grep tester
  219  cat /etc/group | grep tester > testers.txt
  220  ls
  221  cat testers.txt
222  grep devops majedaar/
  223  grep -r devops majedaar/
  224  clear
  225  vim application.log
  226  grep -i error application.log
  227  grep -i info application.log
  228  clear
  229  grep -i event application.log
  230  clear
  231  head application.log | grep info
  232  head application.log | grep -i info
  233  tail application.log | grep -i info
  234  clear
  235  grep -r trace application.log
  236  grep -ir trace application.log
  237  clear
  238  awk '/TRACE/' application.log
  239  clear
  240  awk '/TRACE/  {print $1 }' application.log
  241  clear
  242  awk '/TRACE/  {print $1,$2 }' application.log
  243  awk '/TRACE/  {print $1,$2,$3 }' application.log
  244  awk '/TRACE/  {print $1,$2,$4,$5 }' application.log
  245  clear
  246  awk '/TRACE/  {print $1,$2,$4,$5 }' application.log
  247  clear
  248  awk 'NR>=1 && NR<=10 && /TRACE/' application.log
  249  awk application.log
  250  awk '{print $1,$2,$3}' application.log
  251  awk '$2>=08:53:22 && $2<=08:53:53' application.log
  252  awk '$2>"08:53:22" && $2<"08:53:53"' application.log
  253  history
  ```
# Kubernetes Command History
  
 ```shell  
    1 clear
    2  curl -LO https://lnkd.in/dQvp5rz3 -s https://lnkd.in/d9kd7ByQ
    3  clear
    4  sudo apt update
    5  sudo apt install -y curl wget apt-transport-https
    6  sudo apt install -y docker.io
    7  sudo systemctl enable --now docker
    8  clear
    9  docker ps
```
 ```shell  
   10  sudo chown $USER /var/run/docker.sock
   11  docker ps
   12  curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   13  chmod +x minikube
   14  sudo mv minikube /usr/local/bin/
   15  minikube
   16  clear
   17  curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
   18  chmod +x kubectl
   19  sudo mv kubectl /usr/local/bin/
   20  clear
   21  kubectl --version
   22  kubectl -version
   23  kubectl -v
   24  kubectl --v
   25  kubectl
   26  clera
   27  kubect version
   28  kubectl version
   29  clear
   30  minikube
   31  kubectl
   32  clear
   33  minikube start
   34  clear
   35  kubectl get nodes
   36  docker ps
   37  docker exec -it 79338ebf462f bash
   38  clear
   39  kubectl run my-nginx --image=nginx:latest
   40  kubectl get pods
   41  docker exec -it 79338ebf462f bash
   42  docker ps
   43  clear
   44  mkdir projects
   45  cd projects/
   46  clear
   47  ls
   48  kubectl get namespace
   49  kubectl get pods
   50  kubectl get pods -ns kube-system
   51  kubectl get pods -n kube-system
   52  clear
   53  kubectl get pods -n kube-public
   54  kubectl get pods -n kube-node-lease
   55  kubectl get ns
   56  kubectl create namespace node-app
   57  kubectl get ns
   58  kubectl get pods -n node-app
   59  clear
   60  vim pod.yml
   61  ls
   62  kubectl apply -f pod.yml
   63  kubectl get pods
   64  kubectl get pods -n node-app
   65  clear
   66  ls
   67  cat pod.yml
   68  clear
   69  kubectl get pods
   70  kubectl get pods -n default
   71  kubectl get pods
   72  kubectl get pods -n node-app
   73  minikube ssh
   74  clear
   75  ls
   76  vim replica-set.yml
   77  vim replica-set.yml
   78  kubectl apply -f replica-set.yml
   79  kubectl get pods
   80  kubectl get pods -n node-app
   81  vim replica-set.yml
   82  kubectl apply -f replica-set.yml
   83  kubectl get pods -n node-app
   84  kubectl delete -f replica-set.yml
   85  kubectl get pods -n node-app
   86  clear
   87  vim deployment.yml
   88  cat pod.yml
   89  vim deployment.yml
   90  cat deployment.yml
   91  clear
   92  kubectl apply -f deployment.yml --dry-run
   93  kubectl apply -f deployment.yml --dry-run=client
   94  clear
   95  kubectl apply -f deployment.yml
   96  kubectl get deployments
   97  kubectl get deployments -n node-app
   98  kubectl get pods -n node-app
   99  kubectl delete pod node-app-deployment-7977694c59-b4mpb -n node-app
  100  kubectl get pods -n node-app
  101  kubectl scale deployment node-app-deployment --replicas=6 -n node-app
  102  kubectl get pods -n node-app
  103  kubectl scale deployment node-app-deployment --replicas=1 -n node-app
  104  kubectl get pods -n node-app
  105  clera
  106  clear
  107  kubectl rollout status deployment/node-app-deployment -n node-app
  108  kubectl scale deployment node-app-deployment --replicas=5 -n node-app
  109  kubectl rollout status deployment/node-app-deployment -n node-app
  110  vim deployment.yml
  111  kubectl apply -f deployment.yml
  112  kubectl describe deployment node-app-deployment -n node-app
  113  clear
  114  vim deployment.yml
  115  ls
  116  vim service.yml
  117  cat deployment.yml
  118  vim service.yml
  119  kubectl apply -f service.yml
  120  clear
  121  kubectl get svc -n node-app
  122  curl localhost:30003
  123  minikube service node-app-service --url
  124  clear
  125  minikube service node-app-service -n node-app --url
  126  curl http://192.168.49.2:30003
  127  curl http://192.168.49.2:30003/todo
  128  clear
  129  kubectl get pods -n node-app
  130  kubectl delete node-app-deployment-86797f5d88-lfj6l -n node-app
  131  kubectl delete pod node-app-deployment-86797f5d88-lfj6l -n node-app
  132  curl http://192.168.49.2:30003/todo
  133  clear
  134  curl http://192.168.49.2:30003/todo
  135  clear
  136  kubectl get pods -n node-app
  137  kubect delete pod node-app-deployment-86797f5d88-mvpzd -n node-app
  138  kubectl delete pod node-app-deployment-86797f5d88-mvpzd -n node-app
  139  cat deployment.yml
  140  history
```
# Docker Command History --
 ```shell 
    1  clear
    2  sudo apt-get update
    3  clear
    4  sudo apt-get install docker.io
    5  clear
    6  sudo apt-get install docker.io
    7  systemctl status docker
    8  clear
    9  docker ps
   10  cat /etc/group
   11  sudo usermod -aG docker $USER
   12  cat /etc/group
   13  sudo reboot
   14  clear
   15  docker ps
   16  docker ps -a
   17  mysql
   18  docker run mysql:5.7
   19  clear
   20  docker run -e MYSQL_ROOT_PASSWORD=test@123 mysql:5.7
   21  clear
   22  docker run -d -e MYSQL_ROOT_PASSWORD=test@123 mysql:5.7
   23  docker ps
   24  ls
   25  docker exec -it 014f6d7534a7 bash
   26  clear
   27  mkdir docker-projects
   28  ls
   29  cd docker-projects/
   30  ls
   31  mkdir java-app
   32  cd java-app/
   33  vim Hello.java
   34  cat Hello.java
   35  vim Hello.java
   36  clear
   37  ls
   38  vim Dockerfile
   39  ls
   40  docker build -t java-app:latest .
   41  vim Hello.java
   42  docker build -t java-app:latest .
   43  docker images
   44  clear
   45  docker run java-app:latest
   46  history
   47  clear
   48  docker ps
   49  clear
   50  ls
   51  cd ..
   52  mkdir flask-app
   53  ls
   54  cd flask-app/
   55  ls
   56  vim app.py
   57  vim app.py
   58  ls
   59  rm app.py
   60  git clone https://github.com/LondheShubham153/flask-app-ecs.git
   61  cd flask-app-ecs/
   62  clear
   63  ls
   64  rm Dockerfile
   65  ls
   66  vim Dockerfile
   67  ls
   68  vim Dockerfile
   69  cat Dockerfile
   70  clear
   71  docker build . -t flask-app:latest
   72  clear
   73  docker images
   74  clear
   75  docker run -p 80:80 flask-app:latest
   76  vim requirements.txt
   77  clear
   78  docker build . -t flask-app:latest
   79  clear
   80  docker run -p 80:80 flask-app:latest
   81  clear
   82  cat Dockerfile
   83  cat ../../java-app/Dockerfile
   84  clear
   85  docker run -d -p 80:80 flask-app:latest
   86  clear
   87  ls
   88  docker ps
   89  docker exec -it 51a3d7567303 bash
   90  clear
   91  ls
   92  cd ..
   93  ls
   94  mkdir node-app
   95  cd node-app/
   96  git clone https://github.com/LondheShubham153/node-todo-cicd.git
   97  clear
   98  ls
   99  cd node-todo-cicd/
  100  ls
  101  rm Dockerfile
  102  cat README.md
  103  clear
  104  vim Dockerfile
  105  ls
  106  cat app.js
  107  clear
  108  ls
  109  cat package.json
  110  clear
  111  vim Dockerfile
  112  ls
  113  vim Dockerfile
  114  docker build -t node-app:latest .
  115*
  116  vim Dockerfile
  117  docker build -t node-app:latest .
  118  docker ps
  119  clear
  120  docker run -d node-app:latest
  121  docker ps
  122  docker kill d0d8277b7a28
  123  docker run -d -p 8000:8000 node-app:latest
  124  clear
  125  docker container prune
  126  history

 ```
   

