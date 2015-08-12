## 配置路由文件
```
suse12:~ # cat /etc/sysconfig/network/ifroute-eth0 
# Destination       Dummy/Gateway   Netmask         Device
#
127.0.0.0           0.0.0.0         255.255.255.0   lo    
9.111.250.0         0.0.0.0         255.255.255.0   eth0
default             9.111.250.2     0.0.0.0         eth0
```

See detail: https://www.suse.com/documentation/sles11/book_sle_admin/data/sec_basicnet_manconf.html