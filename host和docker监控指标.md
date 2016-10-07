## 主机host：
主要监控项包含CPU,DISK,KERNEL,KERNEL_VMSTAT,NETSTAT,PROCESS,SYSTEM
CPU中有两个参数，分别为totalcpu和percpu，如果为true经分别采集相关cpu的指标。主要指标有：user，nice，system，idle，iowait，cpu_usage等 
DISK：主要指标有free，total；used(单位字节);uesd_percent;inode_free;inode_total;inode_used.需要注意的是，used_percent指标通过使用used/(used+free)计算得出。 
MEM：主要指标total;available(/proc/meminfo原生值)；available_percent(available / total * 100)；used_percent(used / total * 100) 
NET：通过lsof采集tcp连接状态和udp相关信息。指标：established syn_sent syn_recv fin_wait1 time_wait close listen closing 
PROCESS：收集进程总数个状态组（zombie,sleeping,running),也是通过采集/proc中的数据 
SYSTEM：系统负载,load1;load15;load5

docker:
docker_container_mem,docker_container_cpu,docker_container_net,docker_container_nlkio,docker_,docker_data,docker_metadata。基本上是通过docker api进行采集docker容器相关的监控指标的

监控指标相关链接：
https://my.oschina.net/xxbAndy/blog/751330
http://www.infoq.com/cn/news/2016/08/containermetrics?utm_source=tuicool&utm_medium=referral