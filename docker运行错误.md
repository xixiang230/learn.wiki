# 问题
在执行docker命令
```
docker run -p 8888:8080 -p 8889:50000 jenkins
```
提示
```
docker: Error response from daemon: driver failed programming external connectivity on endpoint quirky_shockley (b9168cf7fd99ed7ccefc76e097d5bd5ceb9a62ed0b08041c0a0417baa907ba40):  (iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0 --dport 8889 -j DNAT --to-destination 172.17.0.2:50000 ! -i docker0: iptables: No chain/target/match by that name.
```

# 解决方法
重启docker即可
```
systemctl restart docker
```
重启docker后，执行
```
iptables -L -n
```
可以看到iptables里面多出了Chain Docker的选项。

 
# 根因
在启动firewalld之后，iptables被激活，此时没有docker chain，重启docker后被加入到iptable里面。