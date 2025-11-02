# 简介

​	这是一个`zabbix`的容器集群，内置`nginx`、`tomcat`、`mysql`主机用于监控。

​	本文件只用于学习参考。

# 使用

- 解压`zabbix.tar.gz`

- 在解压目录里面的`images`里运行`./conf.sh`

  - **注意：如果你还有别的内核参数，请手动配置并删除相应行**
  
- 回到解压目录运行`docker-compose up -d`

- 访问`http://ip:8080`来访问`zabbix`，用户:密码`admin:zabbix`

  