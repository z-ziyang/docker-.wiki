## 下载release二进制 ，命令开启：
https://github.com/google/cadvisor/releases/download/v0.23.0/cadvisor
./cadvisor -storage_driver=influxdb -storage_driver_db=cadvisor -storage_driver_host=192.168.137.49:8086

## 官方参考：
cAdvisor supports exporting stats to InfluxDB. To use InfluxDB, you need to pass some additional flags to cAdvisor telling it where the InfluxDB instance is located:

Set the storage driver as InfluxDB.

 -storage_driver=influxdb
Specify what InfluxDB instance to push data to:

 # The *ip:port* of the database. Default is 'localhost:8086'
 -storage_driver_host=ip:port
 # database name. Uses db 'cadvisor' by default
 -storage_driver_db
 # database username. Default is 'root'
 -storage_driver_user
 # database password. Default is 'root'
 -storage_driver_password
 # Use secure connection with database. False by default
 -storage_driver_secure
