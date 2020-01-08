    1  cd
    2  sudo passwd user
    3  setup
    4  nmtui
    5  docker ps
    6  cd /etc/
    7  cd /etc/yum.repos.d/
    8  ls
    9  yum install doecker
   10  yum install docker
   11  w
   12  tail -n 100 /var/log/secure
   13  cat /etc/redhat-release
   14  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   15  w
   16  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   17  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   18  sudo yum install -y docker-ce docker-ce-cli containerd.io
   19  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   20  sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
   21  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   22  sudo yum install -y docker-ce docker-ce-cli containerd.io
   23  yum install -y yum-utils device-mapper-persistent-data lvm2
   24  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   25  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   26  sudo yum install -y docker-ce docker-ce-cli containerd.io
   27  sudo systemctl start docker
   28  docker --version
   29  exit
   30  meminfo
   31  mem
   32  mem man
   33  uname -r
   34  ca /etc/*release*
   35  cat /etc/*release*
   36  clear
   37  ip addr
   38  yum remove docker docker-clinet docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-engine
   39  rpm -qa|grep docker
   40  exit
   41  ssh root@192.1Cloud@12368.2.105
   42  ssh root@192.168.3.105
   43  yum install -y yum-utils device-mapper-persistent-data lvm2
   44  yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   45  yum install -y docker-ce docker-ce-cli containerd.io
   46  systemctl start docker
   47  docker --version
   48  docker run hello-world
   49  vminfo
   50  meminfo
   51  sudo su -
   52  exit
   53  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   54  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   55  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   56  w
   57  sudo yum install -y docker-ce docker-ce-cli containerd.io
   58  sudo systemctl start docker
   59  sudo docker run hello-world
   60  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   61  sudo yum-config-manager -add-repo https://download.docker.com/linux/centos/docker-ce.repo
   62  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   63  free
   64  free --
   65  exit
   66  cat /etc/redhat-release
   67  ps -ef | grep docker
   68  netstat -plntu
   69  exit
   70  free
   71  sudo yum install -y yum-utils device-mapper-persistent-data lvm2
   72  sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
   73  sudo yum install -y docker-ce docker-ce-cli containerd.io
   74  sudo systemctl start docker
   75  sudo docker run hello-world
   76  docker images
   77  docker container run -d httpd
   78  docker container ps
   79  docker container exec -it recursing_chaum
   80  docker container exec -it recursing_chaum pwd
   81  docker container exec -it recursing_chum /bin/bash
   82  docker container exec -it recursing_chaum /bin/bash
   83  docker container kill recursing_chaum
   84  docker container rm recursing_chaum
   85  docker container run -d -p 80:80 httpd
   86  docker ps
   87  docker network ls
   88  docker network inspect f3c8ec0587e9
   89  docker network ls
   90  docker ps
   91  docker container exec -it infallible_varahamihira pwd
   92  docker container exec -it infallible_varahamihira cat /usr/local/apache2/htdocs
   93  docker container exec -it infallible_varahamihira cat /usr/local/apache2/htdocs/index.html
   94  vi index.html
   95  vi Dockerfile
   96  dcoker image ls
   97  docker image ls
   98  docker build -t httpd:accenture-1.0 .
   99  docker image ls
  100  docker image history 807b69b79479
  101  docker container run -d -p 81:80 httpd:accenture-1.0
  102  docker ps
  103  history
  104  cat Dockerfile
  105  docker image ls
  106  cat index.html
  107  docker ps
  108  docker image ls
  109  docker tag httpd:accenture-1.0 kulbhushanmayer/httpd:accenture-1.0
  110  docker image ls
  111  docker login
  112  docker push kulbhushanmayer/httpd:accenture-1.0
  113  history
  114  ls -ltr
  115  vi index.html
  116  docker build -t httpd:accenture-2.0 .
  117  docker tag httpd:accenture-1.0 kulbhushanmayer/httpd:accenture-2.0
  118  docker tag httpd:accenture-2.0 kulbhushanmayer/httpd:accenture-2.0
  119  docker push kulbhushanmayer/httpd:accenture-2.0
  120  cd /etc/yum.repos.d/
  121  ll
  122  cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF

  123  ll
  124  setenforce 0
  125  sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
  126  yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
  127  systemctl enable --now kubelet
  128  systemctl enable docker
  129  kubeadm init
  130  swapoff -a
  131  vi /etc/hosts
  132  kubeadm init
  133  useradd temp
  134  cat /etc/passwd
  135  ll
  136  touch temp
  137  ls -ltr\
  138  ls -ltr
  139  chown temp:users temp
  140  ls -ltr
  141  kubectl get nodes
  142  kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml --pod-network-cidr=192.168.0.0/16
  143  kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml
  144  kubeadm reset
  145  ifconfig
  146  kubeadm init --apiserver-advertise-address=192.168.3.107 --pod-network-cidr=192.168.0.0/16
  147  kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml
  148  mkdir -p $HOME/.kube
  149    sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  150    sudo chown $(id -u):$(id -g) $HOME/.kube/config
  151  kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml
  152  kubectl get nodes
  153  history
  154  kubectl get nodes
  155  cat /etc/hosts
  156  kubectl get nodes
  157  systemctl status firewalld
  158  systemctl stop firewalld
  159  kubectl get nodes
  160  \
  161  kubectl get nodes
  162  kubeadm token create --print-join-command
  163  kubectl get nodes
  164  yum install -y git
  165  git clone https://github.com/kmayer10/vmware-k8s.git
  166  cd vmware-k8s/
  167  l
  168  ll
  169  cat pod-defination.yml
  170  kubectl get pods
  171  kubectl get pods --all-namespaces
  172  kubectl apply -f pod-defination.yml
  173  kubectl get pods
  174  kubectl describe pod nginx
  175  kubectl delete pod nginx
  176  kubectl get pods
  177  cat rs-defination.yml
  178  kubectl get pods
  179  kubectl apply -f rs-defination.yml
  180  kubectl get pods
  181  kubectl get pods -o wide
  182  vi rs-defination.yml
  183  kubectl apply -f rs-defination.yml
  184  kubectl get pods -o wide
  185  cat rs-defination.yml
  186  cp rs-defination.yml deployment-defination.yml
  187  vi deployment-defination.yml
  188  kubectl apply -f deployment-defination.yml
  189  kubectl get deploy nginx-deployment
  190  kubectl describe deploy nginx-deployment
  191  kubectl ddescribe rs nginx-deployment-7d8d5cfcf8
  192  kubectl describe rs nginx-deployment-7d8d5cfcf8
  193  kubectl describe pod nginx-deployment-7d8d5cfcf8-dlmm9
  194  kubectl get pods
  195  kubectl get pods -o wide
  196  kubectl get pods
  197  kubectl delete pod nginx-deployment-7d8d5cfcf8-wmcq4
  198  kubectl get pods
  199  kubectl get rs
  200  kubectl delete rs nginx-deployment-7d8d5cfcf8
  201  kubectl get rs
  202  kubectl delete rs nginx-rs
  203  kubectl get rs
  204  cat deployment-defination.yml
  205  kubectl get rs
  206  kubectl describe rs nginx-deployment-7d8d5cfcf8
  207  ping 192.168.3.94
  208  kubeadm token create --print-join-command
  209  history
  210  kubectl get nodes
  211  ll
  212  cat deploy-1.yml
  213  ll
  214  cat volume-example.yml
  215  kubectl get nodes
  216  vi deployment-defination.yml
  217  kubectl apply -f deployment-defination.yml
  218  kubectl get pods -o wide
  219  ll
  220  cat deploy-httpd.yml
  221  ll
  222  cat deploy-definition.yml
  223  kubectl get nodes --show-labels
  224  kubectl label node wn-2 type=app-server
  225  kubectl get nodes --show-labels
  226  cat deploy-definition.yml
  227  kubectl apply -f deploy-definition.yml
  228  kubectl get deploy
  229  kubectl get pods
  230  kubectl describe pod nginx-deploy-66f76bb99c-p7ssd
  231  cat deploy-definition.yml
  232  kubectl get nodes
  233  kubectl label node wn-2 tier=front-end
  234  kubectl get nodes
  235  kubectl get pods
  236  vi deploy-definition.yml
  237  cat deploy-definition.yml
  238  kubectl label node wn-2 types=back-end
  239  kubectl get pods
  240  vi deploy-definition.yml
  241  kubectl apply -f deploy-definition.yml
  242  kubectl get pods
  243  kubectl get pods -o wide
  244  vi deploy-definition.yml
  245  kubectl apply -f deploy-definition.yml
  246  kubectl get pods -o wide
  247  cat deploy-definition.yml
  248  kubectl get nodes
  249  kubectl delete node wkn02
  250  kubectl describe node master
  251  ll
  252  cat deploy-withtaint.yml
  253  kubectl taint node wn-2 taintdemo=true:NoSchedule
  254  kubectl describe node wn-1
  255  kubectl describe node wn-2
  256  kubectl describe node wn-2 | grep -i taint
  257  kubectl get nodes
  258  kubectl cordon wn-1
  259  kubectl get nodes
  260  kubectl uncordon wn-1
  261  kubectl get nodes
  262  cat deploy-withtaint.yml
  263  kubectl get rs
  264  cat deploy-withtaint.yml
  265  kubectl apply -f deploy-withtaint.yml
  266  kubectl get poids
  267  kubectl get pods
  268  kubectl get pods -o wide
  269  cat deploy-withtaint.yml
  270  kubectl get pods -o wide
  271  kubectl describe node wn-1 | grep -i taint
  272  kubectl describe node wn-2 | grep -i taint
  273  cat deploy-withtaint.yml
  274  kubectl get pods
  275  kubect delete deploy nginx-deploymentwithtaint
  276  kubectl delete deploy nginx-deploymentwithtaint
  277  kubectl taint node wn-2 taintdemo:NoSchedule-
  278  kubectl describe node wn-2 | grep -i taint
  279  kubectl describe node wn-1 | grep -i taint
  280  kubectl taint node wn-1 taintdemo=true:NoSchedule
  281  kubectl taint node wn-2 taintdemo=true:NoSchedule
  282  kubectl apply -f deploy-withtaint.yml
  283  kubectl get pods
  284  kubectl get pods -o wide
  285  ll
  286  kubectl describe node master | grep -i taint
  287  cat deploy-definition.yml
  288  ll
  289  cat deploy-with-upgrade-stretegy.yml
  290  kubectl get deploy
  291  kubectl rollout history deployment nginx-deployment
  292  kubectl create deployment demo image=yogeshraheja/yogeshk8stest
  293  kubectl create deployment demo --image=yogeshraheja/yogeshk8stest
  294  kubectl get deploy
  295  kubectl describe node wn-1 | grep -i taint
  296  kubectl taint node wn-1 taintdemo:NoSchedule-
  297  kubectl get deploy
  298  kubectl get pods
  299  kubectl expose deployment demo --type=NodePort
  300  kubectl expose deployment demo --type=NodePort --port=80
  301  kubectl get svc
  302  kubectl get pods -o wide
  303  ping wn-1
  304  kubectl get svc
  305  kubectl scale deployment demo --replica=5
  306  kubectl scale deployment demo --replicas=5
  307  kubectl get pods -o wide
  308  kubectl get pods | grep -i demo
  309  kubectl get pods -o wide| grep -i demo
  310  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.26.2/deploy/static/mandatory.yaml
  311  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.26.2/deploy/static/provider/baremetal/service-nodeport.yaml
  312  kubectl get pods --all-namespace
  313  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx
  314  kubectl exec -it nginx-ingress-controller-9dfc54f55-hqs94 /bin/bash
  315  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx
  316  kubectl describe pod nginx-ingress-controller-9dfc54f55-hqs94
  317  kubectl describe pod nginx-ingress-controller-9dfc54f55-hqs94 --all-namespaces
  318  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx
  319  kubectl get pods --all-namespaces
  320  kubectl describe pod nginx-ingress-controller-9dfc54f55-hqs94 --namespace=ingress-nginx
  321  kubectl get deploy --all-namespaces
  322  kubectl delete deploy nginx-deploymentwithtaint nginx-deployment
  323  kubectl edit nginx-ingress-controller
  324  kubectl edit deployment nginx-ingress-controller --all-namespaces
  325  kubectl edit deployment nginx-ingress-controller
  326  kubectl edit deployment nginx-ingress-controller -n ingress-nginx
  327  kubectl get deploy --all-namespaces
  328  kubectl delete deploy nginx-ingress-controller -n ingress-nginx
  329  kubectl get svc --all-namespaces
  330  kubectl delete svc ingress-nginx -n ingress-nginx
  331  vi ingress-deployment.yml
  332  kubectl apply -f ingress-deployment.yml
  333  vi ingress-deployment.yml
  334  kubectl apply -f ingress-deployment.yml
  335  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx --watch
  336  kubectl get svc --all-namespaces
  337  kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/nginx-0.26.2/deploy/static/provider/baremetal/service-nodeport.yaml
  338  kubectl get svc --all-namespaces
  339  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx
  340  kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx -o wide
  341  ping wn-1
  342  vi ingress-controller.yml
  343  kubectl get ingress
  344  kubectl get ingress --all-namespaces
  345  kubectl apply -f ingress-controller.yml
  346  kubectl get ingress --all-namespaces
  347  kubectl get svc --all-namespaces
  348  kubectl get deploy --all-namespaces
  349  kubectl get pods --all-namespaces | grep ingress
  350  kubectl exec -it nginx-ingress-controller-747d4dfc4-v7pr5 /bin/bash
  351  kubectl get pods --all-namespaces | grep ingress
  352  kubectl exec -it nginx-ingress-controller-747d4dfc4-v7pr5 /bin/bash
  353  kubectl scale deployment demo --replicas=1
  354  kubectl get deploy --all-namespaces
  355  kubectl scale deployment nginx-deploy --replicas=1
  356  kubectl get deploy --all-namespaces
  357  kubectl get pods --all-namespaces | grep ingress
  358  kubectl exec -it -n ingress-nginx nginx-ingress-controller-747d4dfc4-v7pr5 /bin/bash
  359  kubectl logs nginx-ingress-controller-747d4dfc4-v7pr5
  360  kubectl logs nginx-ingress-controller-747d4dfc4-v7pr5 -n ingress-nginx
  361  kubectl get pods --all-namespaces | grep ingress
  362  kubectl logs nginx-ingress-controller-747d4dfc4-v7pr5 -n ingress-nginx
  363  kubectl get pods --all-namespaces | grep ingress
  364  kubectl get ing
  365  kubectl describe ing test-ingress
  366  kubectl get svc
  367  kubectl edit demo
  368  kubectl edit svc demo
  369  kubectl delete svc demo
  370  kubectl expose deployment demo --type=ClusterIP --port=80
  371  kubectl logs nginx-ingress-controller-747d4dfc4-v7pr5 -n ingress-nginx
  372  kubectl get svc
  373  kubectl describe svc demo
  374  kubectl get pods --all-namespaces -l app=ingress-nginx
  375  kubectl get pods --all-namespaces
  376  vi apple.yaml
  377  vi banana.yaml
  378  kubectl apply -f apple.yaml
  379  kubectl apply -f banana.yaml
  380  vi ingress/yml
  381  vi ingress.yml
  382  kubectl create -f ingress.yaml
  383  kubectl create -f ingress.yml
  384  kubectl get svc
  385  kubectl get svc --all-namespaces
  386  kubectl get pods -n ingress-nginx
  387  cd ..
  388  git clone https://github.com/nginxinc/kubernetes-ingress.git
  389  cd kubernetes-ingress/
  390  cd deployments/common/
  391  kubectl apply -f common/ns-and-sa.yaml
  392  cd ..
  393  kubectl apply -f common/ns-and-sa.yaml
  394  kubectl apply -f common/default-server-secret.yaml
  395  kubectl apply -f common/nginx-config.yaml
  396  kubectl apply -f common/custom-resource-definitions.yaml
  397  kubectl apply -f rbac/rbac.yaml
  398  ll
  399  kubectl apply -f deployment/nginx-ingress.yaml
  400  kubectl apply -f daemon-set/nginx-ingress.yaml
  401  kubectl get pods --namespace=nginx-ingress
  402  kubectl get pods --all-namespaces
  403  kubectl create -f service/nodeport.yaml
  404  kubectl get pods --namespace=nginx-ingress
  405  kubectl delete --all
  406  kubectl get ns
  407  kubectl delete ns -n ingress-nginx --all
  408  kubectl get pods
  409  kubectl get pods --all-namespaces
  410  kubectl describe node wn-2 | grep -i taint
  411  kubectl taint node wn-2 taintdemo:NoSchedule-
  412  kubectl get ndoes
  413  kubectl get nodes
  414  pwd
  415  cd ../../
  416  ll
  417  git clone https://github.com/thinknyx-technologies-llp/k8s-dashboard.git
  418  cd k8s-dashboard/
  419  ll
  420  kubectl apply -f .
  421  kubectl get pods --all-namespaces
  422  kubectl get psvc --all-namespaces
  423  kubectl get svc --all-namespaces
  424  kubectl get psvc --all-namespaces -o wide
  425  kubectl get pods --all-namespaces -o wide | kubernetes-dashboard
  426  kubectl get pods --all-namespaces -o wide | grep kubernetes-dashboard
  427  kubectl describe pod kubernetes-dashboard-55998ccbbf-dllpn
  428  kubectl get pods --all-namespaces -o wide | grep kubernetes-dashboard
  429  kubectl delete ns kubernetes-dashboard --all
  430  kubectl delete ns -n kubernetes-dashboard --all
  431  kubectl get pods --all-namespaces
  432  kubectl apply -f .
  433  kubectl get pods --all-namespaces -o wide | grep kubernetes-dashboard
  434  kubectl get svc --all-namespaces -o wide | grep kubernetes-dashboard
  435  kubectl describe svc kubernetes-dashboard
  436  kubectl get svc --all-namespaces -o wide | grep kubernetes-dashboard
  437  kubectl get svc --all-namespaces
  438  kubectl describe svc kubernetes-dashboard
  439  kubectl describe svc kubernetes-dashboard -n kubernetes-dashboard
  440  ll
  441  cat 02_dashboard-service.yaml
  442  kubectl get pods --all-namespaces -o wide | grep kubernetes-dashboard
  443  kubectl describe pod kubernetes-dashboard-55998ccbbf-zrzdf -n kubernetes-dashboard
  444  cd ..
  445  cd vmware-k8s/
  446  ll
  447  kubectl get deploy
  448  kubectl expose deployment demo --port 80 --type NodePort
  449  kubectl get svc
  450  kubectl delete svc demo
  451  kubectl expose deployment demo --port 80 --type NodePort
  452  kubectl get svc
  453  kubectl get deploy
  454  kubectl get deploy -o wide
  455  kubectl get pod -o wide
  456  kubectl edit deployment demo
  457  kubectl scale deployment demo --replicas=5
  458  kubectl edit deployment demo
  459  kubectl get pods
  460  kubectl get svc
  461  history
  462  ll
  463  cat nodeAffinity.yml
  464  ll
  465  kubectl get nodes --showlabels
  466  kubectl get nodes --show-labels
  467  cat nodeAffinity.yml
  468  ll
  469  cat deploy-definition.yml
  470  kubectl get deploy
  471  kubectl edit deployment demo
  472  cat deploy-definition.yml
  473  kubectl create deployment demo-2 --image=kulbhushanmayer/httpd:accenture-1.0
  474  kubectl edit deployment demo-2
  475  ll
  476  cat expose-service.yml
  477  cat ../k8s-dashboard/02_dashboard-service.yaml
  478  kubectl get svc
  479  kubectl describe svc demo
  480  kubectl create deploy httpd --image=kulbhushanmayer/httpd:accenture-1.0
  481  kubectl get deploy
  482  kubectl get pods
  483  kubectl describe pod httpd-566d78b947-v9qjq
  484  kubectl delete deploy httpd
  485  kubectl create deploy httpd --image=kulbhushanmayer/httpd:accenture-1.0
  486  kubectl get pods
  487  kubectl get deploy
  488  kubectl get svc
  489  kubectl expose deployment httpd --port 81 --target-port 80 --type NodePort
  490  kubectl get svc
  491  kubectl get pods -o wide
  492  ll
  493  cat expose-service.yml
  494  vi expose-service.yml
  495  history
  496  cat resource-requests.yml
  497  ll
  498  cd ..
  499  ll
  500  cd vmware-k8s/
  501  ll
  502  vi secret.yml
  503  cat secret.yml
  504  kubectl get svc
  505  kubect describe svc httpd
  506  kubectl describe svc httpd
  507  kubectl describe svc demo
  508  cat secret.yml
  509  cd ~
  510  ls -la
  511  cd .docker/
  512  ll
  513  cat config.json
  514  pwd
  515  kubectl create secret generic regcred --from-file=.dockerconfigjson=/root/.docker/config.json> --type=kubernetes.io/dockerconfigjson
  516  kubectl create secret generic regcred --from-file=.dockerconfigjson=/root/.docker/config.json --type=kubernetes.io/dockerconfigjson
  517  kubectl get secrets
  518  cd /etc/yum.repos.d/vmware-k8s/
  519  ll
  520  vi secret.yml
  521  docker login
  522  docker login -u himanshu8693
  523  cat /root/.docker/config.json
  524  cat secret.yml
  525  vi deploy-1.yml
  526  kubectl apply -f deploy-1.yml
  527  kubectl get deploy
  528  kubectl get pods | grep nginx-deployment-withhttpd
  529  kubectl describe pod nginx-deployment-withhttpd-566b4b87f5-2cd4r
  530  kubectl get pods | grep nginx-deployment-withhttpd
  531  vi deploy-1.yml
  532  kubectl apply -f deploy-1.yml
  533  kubectl get pods | grep nginx-deployment-withhttpd
  534  kubectl describe pod nginx-deployment-withhttpd-666dbdf85f-dx9j9
  535  ll
  536  kubectl get secrets
  537  kubectl describe secret regcred
  538  kubectl get deploy
  539  kubectl get pods | grep httpd
  540  kubectl exec -it httpd-566d78b947-24jsk /bin/bash
  541  kubectl deacribe pod httpd-566d78b947-24jsk
  542  kubectl describe pod httpd-566d78b947-24jsk
  543  history
  544  kubectl exec -it httpd-566d78b947-24jsk ls -ltr
  545  kubectl exec -it httpd-566d78b947-24jsk uptime
  546  kubectl exec -it httpd-566d78b947-24jsk date
  547  kubectl exec -it httpd-566d78b947-24jsk ls
  548  kubectl exec -it httpd-566d78b947-24jsk "ls -ltr"
  549  kubectl scale deployment httpd --replicas=5
  550  kubectl get pods
  551  kubectl rollout deployment httpd httpd=kulbhushanmayer/httpd:accenture-2.0
  552  kubectl rollout -h
  553  kubectl set image deployment httpd httpd=kulbhushanmayer/httpd:accenture-2.0
  554  kubectl get pods | grep httpd
  555  kubectl get svc -o wide
  556  kubectl rollout history deployment httpd
  557  kubectl get pods | grep httpd
  558  kubectl delete deployment nginx-deployment-withhttpd
  559  kubectl get pods | grep httpd
  560  kubectl describe pod httpd-7cbc4894b6-lwt9s | grep image
  561  kubectl rollout history deployment httpd
  562  kubectl rollout undo deployment httpd
  563  kubectl describe pod httpd-7cbc4894b6-lwt9s | grep image
  564  kubectl get pods | grep httpd
  565  kubectl describe pod httpd-566d78b947-74hv7 | grep image
  566  kubectl get rs
  567  history
  568  kubectl rollout history deployment httpd
  569  kubectl rollout undo deployment httpd
  570  kubectl get rs
  571  kubectl get pods | grep image
  572  kubectl get pods | grep httpd
  573  kubectl describe pod httpd-7cbc4894b6-4h54s | grep image
  574  kubectl rollout history deployment httpd
  575  kubectl set image deployment httpd httpd=kulbhushanmayer/httpd:1.0
  576  kubectl rollout history deployment httpd
  577  kubectl rollout history deployment httpd REVISION=3
  578  kubectl rollout undo deployment httpd REVISION=3
  579  kubectl rollout undo
  580  kubectl rollout undo  --h
  581  kubectl rollout undo  -h
  582  kubectl rollout history deployment httpd
  583  kubectl rollout undo deployment httpd --to-revision=3
  584  kubectl rollout history deployment httpd
  585  kubectl get pods | grep httpd
  586  kubectl set image deployment httpd httpd=kulbhushanmayer/httpd:1.1
  587  kubectl rollout history deployment httpd
  588  kubectl rollout undo deployment httpd --to-revision=6
  589  kubectl rollout history deployment httpd
  590  kubectl rollout undo deployment httpd
  591  kubectl rollout history deployment httpd
  592  kubectl get rs
  593  kubectl describe rs httpd-7cbc4894b6
  594  history