---
title: Docker 装 sonar
notebook: 专业技能
section: Docker
source: OneNote 本地全文索引导出
---

# Docker 装 sonar

Docker 装 sonar

获取镜像

docker pull postgres:10
docker pull sonarqube:7.9.1-community

启动镜像

docker run -d -p 5432:5432 -e POSTGRES_PASSWORD=1 --name postgres postgres:10
docker run -d -p 9000:9000 -e "SONARQUBE_JDBC_URL=jdbc:postgresql://192.168.114.131:5432/sonar" -e "SONARQUBE_JDBC_USERNAME=postgres" -e "SONARQUBE_JDBC_PASSWORD=1" --name sonarqube sonarqube:7.9.1-community

docker run --name pgdb -e POSTGRES_USER=sonar -e POSTGRES_PASSWORD=sonar -p 5432:5432 -v /data9/postgresql/data:/var/lib/postgresql/data -d postgres

docker run --name sq --link pgdb -e SONARQUBE_JDBC_USERNAME=sonar -e SONARQUBE_JDBC_PASSWORD=sonar -e SONARQUBE_JDBC_URL=jdbc:postgresql://pgdb:5432/sonar -p 9000:9000 -v /data9/sonarqube/data:/opt/sonarqube/data -v /data9/sonarqube/extensions:/opt/sonarqube/extensions -v /data9/sonarqube/logs:/opt/sonarqube/logs -d sonarqube

[报错解决方法]

检查系统vm.max_map_count设置值

[root@localhost /]#  sysctl -a | grep vm.max_map_count

vm.max_map_count = 65536

2、更改系统vm.max_map_count设置值

[root@localhost /]# sysctl -w vm.max_map_count=262144

vm.max_map_count = 262144

** 再次查看 **

[root@localhost /]#   sysctl -a | grep vm.max_map_count

vm.max_map_count = 262144

3、启动SonarQub

[root@localhost /]# docker start sonarqube

sonarqube

[root@localhost /]# docker ps
