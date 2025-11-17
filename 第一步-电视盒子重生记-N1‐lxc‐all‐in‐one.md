# Welcome to the TVbox lxc All in one wiki!


…………





# 首先
下载和你手头设备对应的armbian系统，官方armbian（archlinux/debian/ubuntu....）等都可以。

# 这里
## 推荐 ophub仓库的armbian镜像
(debian/ubuntu不限)

```shell
https://github.com/ophub/amlogic-s9xxx-armbian/tags
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/463f4066-1fa5-44f8-9764-4980844d6e72)

## 找到和你设备型号对应的镜像
（下面以N1举例）

挑选出你最心仪的那个
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/58061f6f-e8d3-484e-ae0b-d4da5062735f)

下载后Rufus写入U盘（TF卡+读卡器）

将U盘、网线插入设备，通电开机

## 在DHCP列表中找到N1的IP

<img width="761" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/18fd57ad-e20f-4869-b77f-c0e98777217b">


## ssh连接进去
<img width="307" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/fa643df3-3a7f-4588-9eae-ae77cc3637dd">


## 随便输入一些乱七八糟你能记的住的密码
<img width="677" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/eefc0193-8a7d-4103-9949-64ff461895ad">

## 配置网络
```shell
nano /etc/network/interfaces
```

## 2024年6月下旬以后的armbian版本需注意
### [2024年6月下旬之后的版本网络配置的变更](https://github.com/cooip-jm/About-openwrt/wiki/%E9%87%8D%E8%A6%81-Arm%E2%80%90PVE-or-LXC-%E5%9C%A8Armbian-2024%E5%B9%B46%E6%9C%88%E4%B8%8B%E6%97%AC%E4%B9%8B%E5%90%8E%E7%9A%84%E7%89%88%E6%9C%AC%E7%BD%91%E7%BB%9C%E9%85%8D%E7%BD%AE%E7%9A%84%E5%8F%98%E6%9B%B4)

### [多加了一些步骤](https://github.com/cooip-jm/About-openwrt/wiki/%E9%87%8D%E8%A6%81-Arm%E2%80%90PVE-or-LXC-%E5%9C%A8Armbian-2024%E5%B9%B46%E6%9C%88%E4%B8%8B%E6%97%AC%E4%B9%8B%E5%90%8E%E7%9A%84%E7%89%88%E6%9C%AC%E7%BD%91%E7%BB%9C%E9%85%8D%E7%BD%AE%E7%9A%84%E5%8F%98%E6%9B%B4#%E5%AE%89%E8%A3%85-ifupdown2%E5%8F%8A%E4%B8%80%E4%BA%9B%E5%B7%A5%E5%85%B7)


# 或者使用Netpaln配置网桥vmbr0

## 安装网桥
```
apt update && apt install bridge-utils -y
```


## 修改配置文件
```
nano /etc/netplan/00-default-use-network-manager.yaml 
```
## 首选networkd

```
## 需要自行操作 
##   systemctl enable systemd-networkd
##   systemctl disable NetworkManager

network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
  bridges:
    vmbr0:
      interfaces: [eth0]
      addresses:
      - 192.168.1.199/24
      routes:
      - to: default
        via: 192.168.1.1
      nameservers:
       addresses:
         - 9.9.9.9
         - 1.1.1.1
```



## 低效率的NetworkManager
```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    eth0:
      dhcp4: no
  bridges:
    vmbr0:
      interfaces: [eth0]
      addresses:
      - 192.168.1.199/24
      routes:
      - to: default
        via: 192.168.1.1
      nameservers:
       addresses:
         - 9.9.9.9
         - 1.1.1.1

```
## 测试
```
netplan try
```


## 应用新的网络配置
```
netplan apply
   
```

<img width="658" alt="image" src="https://github.com/user-attachments/assets/f5147d31-849c-424c-98b0-bb933066650f">

![image](https://github.com/user-attachments/assets/2de1eddb-db49-4aaa-9add-71e96d19e8ef)



### （2024年6月下旬以后版本不建议使用该方式）配置内容，根据自己的IP填写 
### （2024年6月下旬以后版本不建议使用该方式）
### （2024年6月下旬以后版本不建议使用该方式）
```shell

### 2024年6月下旬以后版本不建议使用该方式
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

### 如果要使用macvlan作为基础网络配置可以这样写
```
##### 注意，MACVLAN不是推荐配置方式。
#source /etc/network/interfaces.d/*
auto eth0
iface eth0 inet manual
auto macvlan0
iface macvlan0 inet static
    pre-up ip link add macvlan0 link eth0 type macvlan mode bridge
    address 11.0.9.62
    netmask 255.255.255.0
    gateway 11.0.9.19
    dns-nameservers 11.0.9.10
    post-down ip link del macvlan0 link eth0 type macvlan mode bridge

```
### 临时性尝试macvlan可以在 shell下运行
```
ip link add mvlan0 link eth0 type macvlan mode bridge
ip link set dev mvlan0 up

```
### 然后修改对应lxc的配置文件,将网络部分修改为
```
lxc.network.type = macvlan
## lxc.network.macvlan.mode = bridge ## 可不加该行
lxc.network.flags = up
lxc.network.link = mvlan0
lxc.network.name = eth0
lxc.network.hwaddr = 00:xx:xx:xx:xx:xx ## 可不加，如要加，自己确定好mac地址
lxc.network.mtu = 1500  # 可不加

```


## 换源-网络条件好的忽略
```shell
https://mirrors.bfsu.edu.cn/help/debian/
```
选择和你使用镜像一致的源
<img width="996" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/2e5d32d1-720a-45d1-b1a5-1a62f111ae3c">

nano /etc/apt/sources.list

<img width="809" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/3b2e3ad8-f156-4841-93c8-156b87fb4abe">

## 更新

```shell
apt update && apt upgrade -y
```

## 修正时区
```shell
timedatectl set-timezone Asia/Shanghai
```

## 停用一些服务（根据自己实际情况决定）

NetworkManager服务

```shell
systemctl stop NetworkManager
systemctl disable NetworkManager
```
## 重启网络

```shell
/etc/init.d/networking restart
```
重启后，ssh IP自行修改和你配置的一致


<img width="558" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/0b72e213-d1ef-4ad2-b70f-8452515609fb">



## 写入EMMC
```shell
armbian-install
```
<img width="663" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/5c12dc0e-cfda-4ec7-88d6-a84c249fe078">


## 写完后断电拔U盘重启

