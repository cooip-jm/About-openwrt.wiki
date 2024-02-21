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

具体操作

自行了解

https://wiki.metacubex.one/


https://github.com/MetaCubeX


