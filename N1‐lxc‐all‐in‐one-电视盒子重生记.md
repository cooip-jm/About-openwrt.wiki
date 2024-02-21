# Welcome to the TVbox lxc All in one wiki!

预计会写下面的东西
基于armbian的的电视盒子

通过lxc实现all in one

openwrt

Mihomo

AdGuard 

Docker

Alist 

Apple时间机器
…………





### 首先
下载和你手头设备对应的armbian系统，官方armbian（archlinux/debian/ubuntu....）等都可以。

这里推荐 ophub仓库的armbian镜像(debian/ubuntu不限)
```shell
https://github.com/ophub/amlogic-s9xxx-armbian/tags
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/463f4066-1fa5-44f8-9764-4980844d6e72)

### 找到和你设备型号对应的镜像
（下面以N1举例）

挑选出你最心仪的那个
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/58061f6f-e8d3-484e-ae0b-d4da5062735f)

下载后Rufus写入U盘（TF卡+读卡器）

将U盘、网线插入设备，通电开机

###在DHCP列表中找到N1的IP

<img width="761" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/18fd57ad-e20f-4869-b77f-c0e98777217b">


### ssh连接进去
<img width="307" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/fa643df3-3a7f-4588-9eae-ae77cc3637dd">


### 随便输入一些乱七八糟你能记的住的密码
<img width="677" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/eefc0193-8a7d-4103-9949-64ff461895ad">

###配置网络
```shell
nano /etc/network/interfaces
```

#######====配置内容，更具自己的IP填写
```shell
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual
        dns-nameservers 192.168.0.1

auto vmbr0
iface vmbr0 inet static
        address 192.168.0.3/24
        gateway 192.168.0.1
        bridge-ports eth0
        bridge-stp off
        bridge-fd 0
```
<img width="295" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/ee7a8028-2421-4705-939e-8a71583f533a">

保存退出


###换源-网络条件好的忽略
```shell
https://mirrors.bfsu.edu.cn/help/debian/
```
选择和你使用镜像一致的源
<img width="996" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/2e5d32d1-720a-45d1-b1a5-1a62f111ae3c">

nano /etc/apt/sources.list

<img width="809" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/3b2e3ad8-f156-4841-93c8-156b87fb4abe">

###更新
```shell
apt update && apt upgrade -y
```

### 修正时区
```shell
timedatectl set-timezone Asia/Shanghai
```

### 停用一些服务（根据自己实际情况决定）

NetworkManager服务

```shell
systemctl stop NetworkManager
systemctl disable NetworkManager
```
### 重启网络
```shell
/etc/init.d/networking restart
```
重启后，ssh IP自行修改和你配置的一致


<img width="558" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/0b72e213-d1ef-4ad2-b70f-8452515609fb">



### 写入EMMC
```shell
armbian-install
```
<img width="663" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/5c12dc0e-cfda-4ec7-88d6-a84c249fe078">


写完后断电拔U盘重启

