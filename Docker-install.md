# Overview
AWX team only support container type of install.
awx packagers still need to understand docker approach to report bugs or triage issues.
# prework on Centos 7


* Install rpms
```
yum install -y ansible make git python-pip
pip install --upgrade pip
```
* Install docker
```
yum install -y docker
pip install docker-py
systemctl start docker && systemctl enable docker
```
* Test docker if it is ok
```
docker pull centos
docker run centos /bin/echo "Welcome to the Docker world"
[root~]# docker pull centos
Using default tag: latest
Trying to pull repository docker.io/library/centos ...
latest: Pulling from docker.io/library/centos
5e35d10a3eba: Pull complete
Digest: sha256:dcbc4e5e7052ea2306eed59563da1fec09196f2ecacbe042acbdcd2b44b05270
Status: Downloaded newer image for docker.io/centos:latest
Test run
[root ~]# docker run centos /bin/echo "Welcome to the Docker world"
Welcome to the Docker world
[root~]#
Get into container session
[root@dlp ~]# docker run -i -t centos /bin/bash
[root@64241ed538ed /]# 
Back to host
[root@dlp ~]#     # Ctrl+p, Ctrl+q key to back to Host's console
[root@dlp ~]# docker ps     # show docker process
CONTAINER ID   IMAGE      COMMAND       CREATED         STATUS         PORTS  NAMES
64241ed538ed   centos:7   "/bin/bash"   35 seconds ago  Up 34 seconds         clever_bartik

# connect to container's session
[root@dlp ~]# docker attach 64241ed538ed
[root@64241ed538ed /]#     # connected
# shutdown container's process from Host's console
[root@dlp ~]# docker kill 64241ed538ed
[root@dlp ~]# docker ps
CONTAINER ID    IMAGE          COMMAND       CREATED          STATUS          PORTS     NAMES

```
# Install AWX  using docker

* [Install docker on centos 7](https://www.server-world.info/en/note?os=CentOS_7&p=docker)

```
yum -y install docker
systemctl start docker &&  systemctl enable docker
```
* Make sure no existing container is running.
```

-bash-4.2#  docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
-bash-4.2#  docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
-bash-4.2#

 1003  docker images
 1004  docker ps -a
 1005   docker stop $(docker ps -a -q)
 1006  docker rm $(docker ps -a -q)
 1007  docker ps -a
```

* Check out git
```
cd /root && git clone https://github.com/ansible/awx.git

-bash-4.2# cd /root && git clone https://github.com/ansible/awx.git
Cloning into 'awx'...
remote: Counting objects: 161504, done.
remote: Total 161504 (delta 0), reused 0 (delta 0), pack-reused 161504
Receiving objects: 100% (161504/161504), 194.27 MiB | 13.17 MiB/s, done.
Resolving deltas: 100% (124579/124579), done.
-bash-4.2# pwd;date
/root
Sun Apr 15 00:52:27 EDT 2018
-bash-4.2#
```
* Clean out existing pgdata dir
```
 rm -rf  /tmp/pgdocker/pgdata/*
```
* build
```
cd /root/awx/installer
ansible-playbook -i inventory install.yml
```
* See the running container after above ansible playbook.

```
[root@va32lansible03 installer]# date
Sun Apr 15 00:08:50 EDT 2018
[root@va32lansible03 installer]#
```

* See the containers status
```
docker logs -f awx_task
docker logs -f awx_web
docker logs -f memcached
docker logs -f rabbitmq
docker logs -f postgres
```

* Check http://192.168.1.140
