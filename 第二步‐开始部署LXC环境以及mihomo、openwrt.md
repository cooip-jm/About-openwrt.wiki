# 懒人初级目标

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/7ad2cb16-7909-4a9b-a56b-8fa8e64b68a9)


## 安装lxc环境
```shell
apt-get install lxc
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/ddea77f1-4bec-4da8-9181-eddbb7afa5a0)

## 检查
```shell
lxc-checkconfig
```
<img width="511" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/060b3ddc-f70b-4721-b9c1-803052d49b14">


# 修改lxc默认的一些配置

## /etc/lxc/default.conf 

```
nano /etc/lxc/default.conf 
```

<img width="262" alt="image" src="https://github.com/user-attachments/assets/7bde2c90-3502-49e3-a412-20261f968dc5">

## 可根据自己习惯，在基础配置里增加一些其他的设定

## 禁用lxcbr0启动/etc/default/lxc-net
```
nano /etc/default/lxc-net
```

<img width="300" alt="image" src="https://github.com/user-attachments/assets/6d26c13d-9be3-4916-83a8-46e6a3e32832">



## 创建第一个lxc

### 基于debian的mihomo

```shell
lxc-create --name mihomo --template download -- --dist debian --release bookworm --arch arm64 --server mirrors.bfsu.edu.cn/lxc-images
```

<img width="1062" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/e5ae96d4-a0f1-446c-998d-ac0fa2a74e23">

### 修改配置

```shell
nano /var/lib/lxc/mihomo/config
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/885a8691-4431-479a-b755-15ecc995b980)


使用宿主系统网桥
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/b825e298-7345-4851-b9e6-7f49d2061064)

### 基础环境
```shell
apt install -y  openssh-server nano curl wget git apt-transport-https ca-certificates
```

### 安装mihomo
![telegram-cloud-photo-size-5-6244447463142439184-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/d0dddf1d-8d37-4f10-a9b9-9f7d9be7725d)

![telegram-cloud-photo-size-5-6244447463142439242-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/bff68404-642e-42b9-bdfd-89847bec9360)


![telegram-cloud-photo-size-5-6244447463142439243-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/acffe995-7eb0-4831-87cf-848b3c6f6e6a)

### 退出该lxc
```shell
exit
```

## 配置LXC 内的debian 网络
```s
nano /etc/systemd/network/eth0.network
```

## 根据自己实际情况修改
```s
[Match]
Name=eth0
[Network]
Address=10.10.10.10/24  
DNS=10.10.10.1  
IPForward=yes
IPv6AcceptRA=true
[Route]
Gateway=10.10.10.1
```

## 启、停服务
```s
# 查看网络服务的状态
systemctl status systemd-networkd

# 启动网络服务
systemctl start systemd-networkd

# 停止网络服务
systemctl stop systemd-networkd

# 重启网络服务
systemctl restart systemd-networkd

# 设置开机启动网络服务
systemctl enable systemd-networkd

# 禁止开机启动网络服务
systemctl disable systemd-networkd
```


#  具体操作 mihomo 
```shell

apt install curl nano wget git apt-transport-https ca-certificates apt-utils -y
wget https://github.com/MetaCubeX/mihomo/releases/download/Prerelease-Alpha/mihomo-linux-arm64-alpha-6399347.gz
gzip -d mihomo-linux-arm64-alpha-6399347.gz
chmod 777 mihomo-linux-arm64-alpha-6399347
mv mihomo-linux-arm64-alpha-6399347 /usr/local/bin/mihomo
mkdir /etc/mihomo
nano /etc/mihomo/config.yaml ## 使用官方推荐配置或者自己按照官方例子填写
git clone https://github.com/metacubex/metacubexd.git -b gh-pages /etc/mihomo/ui
nano /etc/systemd/system/mihomo.service   ###官方文档填写
systemctl daemon-reload
systemctl enable mihomo
systemctl start mihomo
```


或者自行了解

```shell
https://wiki.metacubex.one/
```
```shell
https://github.com/MetaCubeX
```

## 第二个lxc openwrt

<img width="1266" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/a8f89c8c-e758-4d4f-8e98-212b040a9265">


## 使用flippy openwrt rootfs
```shell
https://t.me/openwrt_flippy/4924
```

解压到
```shell
tar -zxf openwrt_lxc_template_R24.01.26-flippy-87+-rootfs.tar.gz -C /var/lib/lxc/openwrt/rootfs/
```

### 配置网络

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/b218e1cb-4df5-46b6-a2d9-51894f6f6dae)

```shell
nano /var/lib/lxc/openwrt/config 
```

```shell

# Distribution configuration
lxc.include = /usr/share/lxc/config/common.conf
lxc.arch = aarch64

# Container specific configuration
lxc.apparmor.profile = generated
lxc.apparmor.allow_nesting = 1
lxc.rootfs.path = dir:/var/lib/lxc/openwrt/rootfs
lxc.uts.name = openwrt

# Network configuration eth0
lxc.net.0.type = veth
lxc.net.0.link = vmbr0
lxc.net.0.flags = up


# Network configuration  eth1
lxc.net.1.type = veth
lxc.net.1.link = vmbr0
lxc.net.1.flags = up

# PPPoe
lxc.cgroup2.devices.allow = c 108:0 rwm
lxc.mount.entry = /dev/ppp dev/ppp none bind,create=file

# TUN
lxc.cgroup2.devices.allow = c 10:200 rwm
lxc.mount.entry = /dev/net/tun dev/net/tun none bind,create=file

# 启用N1 的无线网卡
lxc.net.2.type = phys
lxc.net.2.link = wlan0
lxc.net.2.flags = up
lxc.net.2.name = wlan0

```

启动openwrt

```shell
lxc-start openwrt
```
进入
```shell
lxc-attach openwrt
```

退出
```shell
exit
```


###openwrt内配置网络
```shell
nano /etc/config/network 
```
<img width="352" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/13762bc1-5652-49f3-a804-0334e6af198e">


配置好后

输入修改后的IP 地址
<img width="1492" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/ffe2fb76-531b-42b8-a69e-731eab1a2f24">

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/3611699a-5e5c-4fc1-905b-a7b2526d08a1)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/ea4b4812-5c3c-48cb-9ca6-872bbe0d4eb2)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/2c8a585a-aad1-40f1-88fc-15d82d58b7a7)

## 在这个rootfs内启用N1的无线网卡
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/9a8ae7af-c7de-4759-9a64-eb34d6df6d08)



### 配置文件中添加
```s
# 启用N1 的无线网卡
lxc.net.2.type = phys
lxc.net.2.link = wlan0
lxc.net.2.flags = up
lxc.net.2.name = wlan0
```
### 保存并重启这个lxc
<img width="1263" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/ed1563c1-d90f-4987-976c-68a294158215">


<img width="1150" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/adee9c0a-4835-4cf8-b86e-37bfbb6698d9">


## 第三个lxc 自定义openwrt
以官方openwrt举例
```shell
https://openwrt.org/
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/9d0bf136-032b-4c6b-b3b9-567775569ed0)


![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/af355738-dec5-458d-9b89-1a3803d89cd7)

下载rootfs

```shell
wget https://downloads.openwrt.org/releases/23.05.2/targets/armsr/armv8/openwrt-23.05.2-armsr-armv8-rootfs.tar.gz
```

解压到lxc目录内，oWrt自己手动创建

```shell
tar -xzf openwrt-23.05.2-armsr-armv8-rootfs.tar.gz -C /var/lib/lxc/oWrt/rootfs
```
增加配置文件

```shell
nano /var/lib/lxc/oWrt/config
```


![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/c0432267-8454-4265-907f-deda110d7bec)

```shell
# Distribution configuration
lxc.include = /usr/share/lxc/config/common.conf
lxc.arch = aarch64

# Container specific configuration
lxc.apparmor.profile = generated
lxc.apparmor.allow_nesting = 1
lxc.rootfs.path = dir:/var/lib/lxc/oWrt/rootfs
lxc.uts.name = openwrt

# Network configuration eth0
lxc.net.0.type = veth
lxc.net.0.link = vmbr0
lxc.net.0.flags = up


# Network configuration  eth1 根据自身需求决定是否添加该项
lxc.net.1.type = veth
lxc.net.1.link = vmbr0
lxc.net.1.flags = up

# PPPoe 根据自身需求决定是否添加该项
lxc.cgroup2.devices.allow = c 108:0 rwm
lxc.mount.entry = /dev/ppp dev/ppp none bind,create=file

# TUN 根据自身需求决定是否添加该项
lxc.cgroup2.devices.allow = c 10:200 rwm
lxc.mount.entry = /dev/net/tun dev/net/tun none bind,create=file

```


### 启动并进入
```shell
lxc-start oWrt
lxc-attach oWrt
```

### 修改root密码
```shell
passwd
```

### 修改openwrt网络
```shell
vi /etc/config/network
```

### 重启网络
```shell
/etc/init.d/network restart
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/81442af8-c400-4f61-91d8-aaaaddb91faa)

### 浏览器访问你修改的IP
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/610e5c5d-6c91-4b21-b725-b9c6f2ab2ac7)


### 如果要拨号，删除这个接口
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/2cb32813-bddd-4672-8990-b83ccd8bb4d4)


### 稍微配置一下 网关、DNS 根据自己实际情况来
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/df953295-1432-4492-9c03-26c0494745d5)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/d8544571-f9a0-4e9a-9c33-056b8c6e7818)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/30d717e1-fb86-4f36-b7e2-60102e7f97f2)


### 网络诊断一下，没问题的话进行下一步
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/1707fe83-c082-4c0a-a906-aa67513240bc)

### 配置基础换进
我仓库里写了三个非常简陋的基础脚本，凑合用用。

你们有更好的，欢迎PR
### 官方openwrt安装中文、和设置时区和一些基础环境的，脚本。
```shell
wget -O - https://raw.githubusercontent.com/cooip-jm/About-openwrt/main/bash.sh | sh -s -- -v
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/f19ce49d-4f44-4f49-a298-9960c4844337)

运行完后
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/5e7134df-453a-4de5-8aad-6acb4e976da6)
### 这个用于拨号足够了，非常轻量化


### passwall 官方openwrt安装 仅限ARM
```shell
wget -O - https://raw.githubusercontent.com/cooip-jm/About-openwrt/main/install-passwall.sh | sh -s -- -v
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/74f713bb-e449-4a21-abd0-df5d75d56c76)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/49816bb3-a7ff-4156-9ede-042b4536b167)

### openclash 官方openwrt安装
```shell
wget -O - https://raw.githubusercontent.com/cooip-jm/About-openwrt/main/openclash-install.sh | sh -s -- -v
```
## 上面只是为了演示

## 额外的一些配置，比如v6 DNS
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/585a22b6-42de-4790-b764-7f5e7a26b2f5)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/db00bc7b-e68c-4c0b-824d-fd9a0cb2b142)

## 计划任务重，自动更新openwrt软件包
```s
opkg update && opkg list-upgradable | cut -f 1 -d ' ' | xargs opkg upgrade
```

### 使用mihomo作为网关的话，后两个可以忽略。。。。。。。。。。。


# lxc 自动启动
## 在配置文件里增加
```s
lxc.start.auto = 1
```
## 如果要所有的lxc都自动启动
## 运行lxc-autostart --all


# 配置
## 宿主系统
```s
nano /etc/systemd/system/lxc-start.service
```

```s
[Unit]
Description="LXC autostart for lxc user"

[Service]
ExecStartPre=/bin/sleep 15
ExecStart=/usr/bin/lxc-autostart --all

[Install]
WantedBy=default.target
```
<img width="318" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/5d95797d-6f1d-4461-bd44-50fb8741f1df">

## 启用服务

```s
systemctl daemon-reload
systemctl enable lxc-start.service
systemctl start lxc-start.service
systemctl status lxc-start.service
```
<img width="815" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/63125ea4-4ab7-474d-9a41-17f9dfbb683a">

# 关于debian/ubuntu 或使用(systemd)journalctl在 lxc中的日志相关操作

## 查看日志占用
```s
journalctl --disk-usage
```

## 清理方法可以采用按照日期清理，或者按照允许保留的容量清理
```s
journalctl --vacuum-time=2d
journalctl --vacuum-size=500M
```

## 如果要手工删除日志文件，则在删除前需要先轮转一次journal日志
```s
systemctl kill --kill-who=main --signal=SIGUSR2 systemd-journald.service
```

## 要启用日志限制持久化配置，可以修改 /etc/systemd/journald.conf
```s
SystemMaxUse=16M
ForwardToSyslog=no
```

## 然后重启服务
```s
systemctl restart systemd-journald.service
```