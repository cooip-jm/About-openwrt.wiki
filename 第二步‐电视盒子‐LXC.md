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
apt install -y  openssh-server nano curl wget apt-transport-https ca-certificates
```

### 安装mihomo
![telegram-cloud-photo-size-5-6244447463142439184-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/d0dddf1d-8d37-4f10-a9b9-9f7d9be7725d)

![telegram-cloud-photo-size-5-6244447463142439242-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/bff68404-642e-42b9-bdfd-89847bec9360)


![telegram-cloud-photo-size-5-6244447463142439243-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/acffe995-7eb0-4831-87cf-848b3c6f6e6a)

### 退出该lxc
```shell
exit
```


具体操作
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

### 使用flippy openwrt rootfs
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



## 第三个lxc 自定义openwrt

