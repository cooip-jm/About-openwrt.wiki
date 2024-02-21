## 安装lxc环境
apt-get install lxc

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/ddea77f1-4bec-4da8-9181-eddbb7afa5a0)

## 检查
lxc-checkconfig

<img width="511" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/060b3ddc-f70b-4721-b9c1-803052d49b14">


## 创建第一个lxc
### 基于debian的mihomo
lxc-create --name mihomo --template download -- --dist debian --release bookworm --arch arm64 --server mirrors.bfsu.edu.cn/lxc-images
<img width="1062" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/e5ae96d4-a0f1-446c-998d-ac0fa2a74e23">
### 修改配置
nano /var/lib/lxc/mihomo/config

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/885a8691-4431-479a-b755-15ecc995b980)


使用宿主系统网桥
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/b825e298-7345-4851-b9e6-7f49d2061064)

### 基础环境
apt install -y  openssh-server nano curl wget apt-transport-https ca-certificates

### 安装mihomo
![telegram-cloud-photo-size-5-6244447463142439184-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/d0dddf1d-8d37-4f10-a9b9-9f7d9be7725d)

![telegram-cloud-photo-size-5-6244447463142439242-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/bff68404-642e-42b9-bdfd-89847bec9360)


![telegram-cloud-photo-size-5-6244447463142439243-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/acffe995-7eb0-4831-87cf-848b3c6f6e6a)

### 退出该lxc
exit


具体操作

自行了解

https://wiki.metacubex.one/


https://github.com/MetaCubeX



## 使用openwrt rootfs

lxc-create --name openwrt --template download -- --dist openwrt --release 23.05 --arch arm64 --server mirrors.bfsu.edu.cn/lxc-images

<img width="1061" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/8fc7ee27-251d-4d4a-b37d-272cf2df7068">

### 配置网络

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/b218e1cb-4df5-46b6-a2d9-51894f6f6dae)

####### Network configuration eth0

lxc.net.0.type = veth

lxc.net.0.link = vmbr0

lxc.net.0.flags = up


####### Network configuration  eth1

lxc.net.1.type = veth

lxc.net.1.link = vmbr0

lxc.net.1.flags = up


####### PPPoe

lxc.cgroup2.devices.allow = c 108:0 rwm

lxc.mount.entry = /dev/ppp dev/ppp none bind,create=file

