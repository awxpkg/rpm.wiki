# Overview
AWX team only support container type of install.
awx packagers still need to understand docker approach to report bugs or triage issues.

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

* Check http://192.168.1.140

## more docker admin examples
* Start
* connecting to postgresql container
```
-bash-4.2# docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS              PORTS                                                 NAMES
ee8a11116705        ansible/awx_task:latest      "/tini -- /bin/sh ..."   6 hours ago         Up 9 minutes        8052/tcp                                              awx_task
9983de56953f        ansible/awx_web:latest       "/tini -- /bin/sh ..."   6 hours ago         Up 6 hours          0.0.0.0:80->8052/tcp                                  awx_web
777c40f8a906        memcached:alpine             "docker-entrypoint..."   6 hours ago         Up 6 hours          11211/tcp                                             memcached
120793589bdd        ansible/awx_rabbitmq:3.7.4   "docker-entrypoint..."   6 hours ago         Up 6 hours          4369/tcp, 5671-5672/tcp, 15671-15672/tcp, 25672/tcp   rabbitmq
18566213529e        postgres:9.6                 "docker-entrypoint..."   6 hours ago         Up 6 hours          5432/tcp                                              postgres
-bash-4.2# docker exec -it postgres bash
```
* connecting to postgres DB
```
root@18566213529e:/# su postgres
$ psql
psql (9.6.8)
Type "help" for help.
```
* list out all the table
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
* connect to awx PG database
```
postgres=# \c awx
You are now connected to database "awx" as user "postgres".
awx=# \dt
```
* Display all the tabe in AWX db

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
 public | django_content_type                                    | table | awx
 public | django_migrations                                      | table | awx
 public | django_session                                         | table | awx
 public | django_site                                            | table | awx
 public | djcelery_crontabschedule                               | table | awx
 public | djcelery_intervalschedule                              | table | awx
 public | djcelery_periodictask                                  | table | awx
 public | djcelery_periodictasks                                 | table | awx
 public | djcelery_taskstate                                     | table | awx
 public | djcelery_workerstate                                   | table | awx
 public | main_activitystream                                    | table | awx
 public | main_activitystream_ad_hoc_command                     | table | awx
 public | main_activitystream_credential                         | table | awx
 public | main_activitystream_credential_type                    | table | awx
 public | main_activitystream_custom_inventory_script            | table | awx
 public | main_activitystream_group                              | table | awx
 public | main_activitystream_host                               | table | awx
 public | main_activitystream_instance_group                     | table | awx
 public | main_activitystream_inventory                          | table | awx
 public | main_activitystream_inventory_source                   | table | awx
 public | main_activitystream_inventory_update                   | table | awx
 public | main_activitystream_job                                | table | awx
 public | main_activitystream_job_template                       | table | awx
 public | main_activitystream_label                              | table | awx
 public | main_activitystream_notification                       | table | awx
 public | main_activitystream_notification_template              | table | awx
 public | main_activitystream_o_auth2_access_token               | table | awx
 public | main_activitystream_o_auth2_application                | table | awx
 public | main_activitystream_organization                       | table | awx
 public | main_activitystream_project                            | table | awx
 public | main_activitystream_project_update                     | table | awx
 public | main_activitystream_role                               | table | awx
 public | main_activitystream_schedule                           | table | awx
 public | main_activitystream_team                               | table | awx
 public | main_activitystream_unified_job                        | table | awx
 public | main_activitystream_unified_job_template               | table | awx
 public | main_activitystream_user                               | table | awx
 public | main_activitystream_workflow_job                       | table | awx
 public | main_activitystream_workflow_job_node                  | table | awx
 public | main_activitystream_workflow_job_template              | table | awx
 public | main_activitystream_workflow_job_template_node         | table | awx
 public | main_adhoccommand                                      | table | awx
 public | main_adhoccommandevent                                 | table | awx
 public | main_channelgroup                                      | table | awx
 public | main_credential                                        | table | awx
 public | main_credentialtype                                    | table | awx
 public | main_custominventoryscript                             | table | awx
 public | main_fact                                              | table | awx
 public | main_group                                             | table | awx
 public | main_group_hosts                                       | table | awx
 public | main_group_inventory_sources                           | table | awx
 public | main_group_parents                                     | table | awx
 public | main_host                                              | table | awx
 public | main_host_inventory_sources                            | table | awx
 public | main_instance                                          | table | awx
 public | main_instancegroup                                     | table | awx
 public | main_instancegroup_instances                           | table | awx
 public | main_inventory                                         | table | awx
 public | main_inventory_instance_groups                         | table | awx
 public | main_inventorysource                                   | table | awx
 public | main_inventoryupdate                                   | table | awx
 public | main_inventoryupdateevent                              | table | awx
 public | main_job                                               | table | awx
 public | main_jobevent                                          | table | awx
 public | main_jobevent_hosts                                    | table | awx
 public | main_jobhostsummary                                    | table | awx
 public | main_joblaunchconfig                                   | table | awx
 public | main_joblaunchconfig_credentials                       | table | awx
 public | main_joborigin                                         | table | awx
 public | main_jobtemplate                                       | table | awx
 public | main_label                                             | table | awx
 public | main_notification                                      | table | awx
 public | main_notificationtemplate                              | table | awx
 public | main_oauth2accesstoken                                 | table | awx
 public | main_oauth2application                                 | table | awx
 public | main_organization                                      | table | awx
 public | main_organization_instance_groups                      | table | awx
 public | main_organization_notification_templates_any           | table | awx
 public | main_organization_notification_templates_error         | table | awx
 public | main_organization_notification_templates_success       | table | awx
 public | main_profile                                           | table | awx
 public | main_project                                           | table | awx
 public | main_projectupdate                                     | table | awx
 public | main_projectupdateevent                                | table | awx
 public | main_rbac_role_ancestors                               | table | awx
 public | main_rbac_roles                                        | table | awx
 public | main_rbac_roles_members                                | table | awx
 public | main_rbac_roles_parents                                | table | awx
 public | main_schedule                                          | table | awx
 public | main_schedule_credentials                              | table | awx
 public | main_smartinventorymembership                          | table | awx
 public | main_systemjob                                         | table | awx
 public | main_systemjobevent                                    | table | awx
 public | main_systemjobtemplate                                 | table | awx
 public | main_team                                              | table | awx
 public | main_towerschedulestate                                | table | awx
 public | main_unifiedjob                                        | table | awx
 public | main_unifiedjob_credentials                            | table | awx
 public | main_unifiedjob_dependent_jobs                         | table | awx
 public | main_unifiedjob_labels                                 | table | awx
 public | main_unifiedjob_notifications                          | table | awx
 public | main_unifiedjobtemplate                                | table | awx
 public | main_unifiedjobtemplate_credentials                    | table | awx
 public | main_unifiedjobtemplate_instance_groups                | table | awx
 public | main_unifiedjobtemplate_labels                         | table | awx
 public | main_unifiedjobtemplate_notification_templates_any     | table | awx
 public | main_unifiedjobtemplate_notification_templates_error   | table | awx
 public | main_unifiedjobtemplate_notification_templates_success | table | awx
 public | main_usersessionmembership                             | table | awx
 public | main_workflowjob                                       | table | awx
 public | main_workflowjobnode                                   | table | awx
 public | main_workflowjobnode_always_nodes                      | table | awx
 public | main_workflowjobnode_credentials                       | table | awx
 public | main_workflowjobnode_failure_nodes                     | table | awx
 public | main_workflowjobnode_success_nodes                     | table | awx
 public | main_workflowjobtemplate                               | table | awx
 public | main_workflowjobtemplatenode                           | table | awx
 public | main_workflowjobtemplatenode_always_nodes              | table | awx
 public | main_workflowjobtemplatenode_credentials               | table | awx
 public | main_workflowjobtemplatenode_failure_nodes             | table | awx
 public | main_workflowjobtemplatenode_success_nodes             | table | awx
 public | network_ui_client                                      | table | awx
 public | network_ui_device                                      | table | awx
 public | network_ui_interface                                   | table | awx
 public | network_ui_link                                        | table | awx
 public | network_ui_topology                                    | table | awx
 public | network_ui_topologyinventory                           | table | awx
 public | oauth2_provider_grant                                  | table | awx
 public | oauth2_provider_refreshtoken                           | table | awx
 public | social_auth_association                                | table | awx
 public | social_auth_code                                       | table | awx
 public | social_auth_nonce                                      | table | awx
 public | social_auth_partial                                    | table | awx
 public | social_auth_usersocialauth                             | table | awx
 public | sso_userenterpriseauth                                 | table | awx
 public | taggit_tag                                             | table | awx
 public | taggit_taggeditem                                      | table | awx
(146 rows)

awx=#

```
* no home dir for postgres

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