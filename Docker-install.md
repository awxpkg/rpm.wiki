# Overview
* AWX team currently(04/15/2018) [only support container type of install](https://github.com/ansible/awx/issues/989).
* We need to understand docker install approach, in order to report bugs or triage issues from AWX.
* Goal of following procedure is to have following 5 containers running on a CentOS 7 host
```
CONTAINER ID        IMAGE                        COMMAND                 PORTS                                                 NAMES
ee8a11116705        ansible/awx_task:latest      "/tini -- /bin/sh ..."  8052/tcp                                              awx_task
9983de56953f        ansible/awx_web:latest       "/tini -- /bin/sh ..."  0.0.0.0:80->8052/tcp                                  awx_web
777c40f8a906        memcached:alpine             "docker-entrypoint..."  11211/tcp                                             memcached
120793589bdd        ansible/awx_rabbitmq:3.7.4   "docker-entrypoint..."  4369/tcp, 5671-5672/tcp, 15671-15672/tcp, 25672/tcp   rabbitmq
18566213529e        postgres:9.6                 "docker-entrypoint..."  5432/tcp                                              postgres
```
# prework on Centos 7

host is using 192.168.1.140 IP. a VMware VM running on VMWare Pro workstation on Windows 10.

* Install rpms
```
yum install -y ansible make git python-pip
pip install --upgrade pip
```
* [Install docker on CentOS 7](https://www.server-world.info/en/note?os=CentOS_7&p=docker&f=1)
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
```
* Remove existing docker containers. (not an upgrade yet.)
```
# list out existing docker image we downloaded.
docker images
# list out if there is any running container process.
docker ps -a
# Stop the docker
docker stop $(docker ps -a -q)

# remove old/existing containers.
docker rm $(docker ps -a -q)

# make sure all container are gone.
docker ps -a
# remove older images
docker rmi -f $(docker images -qa)
```
* Clean out existing pgdata dir
```
 rm -rf  /tmp/pgdocker/pgdata/*
```
* We should see following fresh/empty docker environment.

```
-bash-4.2# docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
-bash-4.2# docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
-bash-4.2#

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

* see the current version from git command.
```
-bash-4.2# git describe --long --first-parent |cut -f1-2 -d- |sed 's/-/./'
1.0.6.1
-bash-4.2# git log -1
commit 1e4c2f6d4f641c49d2bc14817d10901684b7c92b
Merge: 327d3c3 791cc06
Author: Ryan Petrello <lists@ryanpetrello.com>
Date:   Fri Apr 27 16:24:16 2018 -0400

    Merge pull request #1814 from jaredevantabor/1811-sockets

    Adds liveUpdates flag for the UI back in
-bash-4.2# pwd
/root/awx
-bash-4.2#

```
* build
```
cd /root/awx/installer
ansible-playbook -i inventory install.yml
```
* See the running container after above ansible playbook.

```
-bash-4.2# docker  ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS                                                 NAMES
ee8a11116705        ansible/awx_task:latest      "/tini -- /bin/sh ..."   3 minutes ago       Up 3 minutes        8052/tcp                                              awx_task
9983de56953f        ansible/awx_web:latest       "/tini -- /bin/sh ..."   3 minutes ago       Up 3 minutes        0.0.0.0:80->8052/tcp                                  awx_web
777c40f8a906        memcached:alpine             "docker-entrypoint..."   5 minutes ago       Up 5 minutes        11211/tcp                                             memcached
120793589bdd        ansible/awx_rabbitmq:3.7.4   "docker-entrypoint..."   5 minutes ago       Up 5 minutes        4369/tcp, 5671-5672/tcp, 15671-15672/tcp, 25672/tcp   rabbitmq
18566213529e        postgres:9.6                 "docker-entrypoint..."   5 minutes ago       Up 5 minutes        5432/tcp                                              postgres
-bash-4.2#

```

* See the containers status
```
docker logs -f awx_task
docker logs -f awx_web
docker logs -f memcached
docker logs -f rabbitmq
docker logs -f postgres
```

* Check http://192.168.1.186

## more docker admin examples

* See existing running containers
```
-bash-4.2# docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS                                                 NAMES
ee8a11116705        ansible/awx_task:latest      "/tini -- /bin/sh ..."   6 hours ago         Up 9 minutes        8052/tcp                                              awx_task
9983de56953f        ansible/awx_web:latest       "/tini -- /bin/sh ..."   6 hours ago         Up 6 hours          0.0.0.0:80->8052/tcp                                  awx_web
777c40f8a906        memcached:alpine             "docker-entrypoint..."   6 hours ago         Up 6 hours          11211/tcp                                             memcached
120793589bdd        ansible/awx_rabbitmq:3.7.4   "docker-entrypoint..."   6 hours ago         Up 6 hours          4369/tcp, 5671-5672/tcp, 15671-15672/tcp, 25672/tcp   rabbitmq
18566213529e        postgres:9.6                 "docker-entrypoint..."   6 hours ago         Up 6 hours          5432/tcp                                              postgres
-bash-4.2# 
```
* connecting to postgres DB container.
```
-bash-4.2# docker exec -it postgres bash
root@18566213529e:/# su postgres
$ psql
psql (9.6.8)
Type "help" for help.
```

* List out all the database from postres account.

```
postgres=# \l
                                 List of databases
   Name    |  Owner   | Encoding |  Collate   |   Ctype    |   Access privileges
-----------+----------+----------+------------+------------+-----------------------
 awx       | awx      | UTF8     | en_US.utf8 | en_US.utf8 |
 postgres  | postgres | UTF8     | en_US.utf8 | en_US.utf8 |
 template0 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
 template1 | postgres | UTF8     | en_US.utf8 | en_US.utf8 | =c/postgres          +
           |          |          |            |            | postgres=CTc/postgres
(4 rows)

postgres=#

```

* Connect to awx db.

```
postgres=# \c awx
You are now connected to database "awx" as user "postgres".
awx=# \dt
```

* Display all the tabes in AWX db.

conf_setting is table we like to see. 

```
awx=# \dt
                                List of relations
 Schema |                          Name                          | Type  | Owner
--------+--------------------------------------------------------+-------+-------
 public | auth_group                                             | table | awx
 public | auth_group_permissions                                 | table | awx
 public | auth_permission                                        | table | awx
 public | auth_user                                              | table | awx
 public | auth_user_groups                                       | table | awx
 public | auth_user_user_permissions                             | table | awx
 public | celery_taskmeta                                        | table | awx
 public | celery_tasksetmeta                                     | table | awx
 public | conf_setting                                           | table | awx
<snipped>                                
(146 rows)

awx=#

```
* list out current stored keys in conf_setting.

Following example doesn't have a LDAP correct settings.
```
awx=# select key from conf_setting where key like 'AUTH%';
              key
-------------------------------
 AUTH_LDAP_USER_DN_TEMPLATE
 AUTH_LDAP_SERVER_URI
 AUTH_LDAP_BIND_DN
 AUTH_LDAP_BIND_PASSWORD
 AUTH_LDAP_START_TLS
 AUTH_LDAP_USER_SEARCH
 AUTH_LDAP_USER_ATTR_MAP
 AUTH_LDAP_GROUP_SEARCH
 AUTH_LDAP_GROUP_TYPE
 AUTH_LDAP_GROUP_TYPE_PARAMS
 AUTH_LDAP_REQUIRE_GROUP
 AUTH_LDAP_DENY_GROUP
 AUTH_LDAP_USER_FLAGS_BY_GROUP
 AUTH_LDAP_ORGANIZATION_MAP
 AUTH_LDAP_TEAM_MAP
(15 rows)

awx=#

```
## Insert LDAP setting directly.
* due to this bug.
* pg insert commands

```
INSERT INTO link (url, name)
VALUES
 ('http://www.postgresqltutorial.com','PostgreSQL Tutorial');
```
* end
## Errors

* No home dir for postgres user on centos 7 host.

```
awx=# \q
could not save history to file "/home/postgres/.psql_history": No such file or directory
$
root@18566213529e:/# su postgres

root@18566213529e:/# ls /home
root@18566213529e:/# mkdir /home/postgres
root@18566213529e:/# id postgres
uid=999(postgres) gid=999(postgres) groups=999(postgres),109(ssl-cert)
root@18566213529e:/#
```

* Fix:
```
root@18566213529e:/# chown -R postgres:postgres /home/postgres
root@18566213529e:/# set -o emacs
root@18566213529e:/# su postgres
$ ls
bin  boot  dev  docker-entrypoint-initdb.d  docker-entrypoint.sh  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
$ pwd
/
$
root@18566213529e:/#

```
* END
# Enable HTTPS
* TBC.
# References:
* https://blog.georgejose.com/moving-my-http-website-to-https-using-letsencrypt-haproxy-and-docker-deb56ff6be9b
* https://www.codelitt.com/blog/nginx/
* PR to ease the Version upgrade https://github.com/ansible/tower-cli/pull/508