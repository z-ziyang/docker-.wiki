创建数据库：
create database mydb
创建用户：
create user "bigdata" with password 'bigdata' with all privileges
查看数据库：
show databases;
数据插入：
insert bigdata,host=server001,regin=HC load=88
切换数据库：
 use mydb
查看数据库中有哪些measurement(类似数据库中的表):
show measurements
查询：
select * from cpu limit 2
查询一小时前开始到现在结束的：
#select load from cpu where time > now() - 1h
查询从历史纪元开始到1000天之间：
#select load from cpu where time < now() + 1000d
查找一个时间区间：
#select load from cpu where time > '2016-08-18' and time < '2016-09-19'
查询一个小时间区间的数据，比如在September 18, 2016 21:24:00:后的6分钟：
#select load from cpu where time > '2016-09-18T21:24:00Z' +6m
使用正则查询所有measurement的数据：
#select * from /.*/ limit 1
#select * from /^docker/ limit 3
#select * from /.*mem.*/ limit 3
正则匹配加指定tag：（=~ !~）
#select * from cpu where "host" !~ /.*HC.*/ limit 4
#SELECT * FROM "h2o_feet" WHERE ("location" =~ /.*y.*/ OR "location" =~ /.*m.*/) AND "water_level" > 0 LIMIT 4
排序：group by的用法必须得是在复合函数中进行使用
#select count(type) from events group by time(10s)
#select count(type) from events group by time(10s),type
给查询字段做tag：
#select count(type) as number_of_types group by time(10m)
#select count(type) from events group by time(1h) where time > now() - 3h
使用fill字段：
#select count(type) from events group by time(1h) fill(0)/fill(-1)/fill(null) where time > now() - 3h
数据聚合：
select count(type) from user_events merge admin_events group by time(10m)