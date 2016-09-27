1）、InfluxDB安装与配置：

   InfluxDB的0.8.8或是0.9.6版本，安装都是通过rpm直接安装，区别只是数据库的“表”不一样而已，所以会影响到Grafana过滤数据，这些不是重点，重点是Grafana数据的清理。

（1）、InfluxDB安装：

wget https://repos.influxdata.com/centos/6/x86_64/stable/influxdb-0.9.6-1.x86_64.rpm
rpm -vih influxdb-0.9.6-1.x86_64.rpm
vi /etc/influxdb/influxdb.conf 
    hostname = "192.168.16.234"
/etc/init.d/influxdb start
  Web页面：

   http://192.168.16.234:8083/

 

（2）、InfluxDB配置：

   此步，需要配置提供Cadvisor写入数据的InfluxDB库，和提供grafana访问的用户名和密码

   InfluxDB可以通过web界面或是influx命令行，进行操作。

    数据库：cadvisor

    用户名：root

    密码： root

[root@localhost ]# influx
> CREATE DATABASE cadvisor
> CREATE USER "root" WITH PASSWORD 'root' WITH ALL PRIVILEGES
> exit
 