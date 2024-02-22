# 开一个debian的LXC

```s
lxc-create --name Alist --template download -- --dist debian --release bookworm --arch arm64 --server mirrors.bfsu.edu.cn/lxc-images
```
<img width="599" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/0cbc9207-35ca-475c-8855-75934ae0a7ff">

## 简单配置一下
```s
nano /var/lib/lxc/Alist/config 
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/a69f9e26-3620-4c92-bf49-1d7c20136ac3)

```shell
# Distribution configuration
lxc.include = /usr/share/lxc/config/common.conf
lxc.arch = linux64

# Container specific configuration
lxc.apparmor.profile = generated
lxc.apparmor.allow_nesting = 1
lxc.rootfs.path = dir:/var/lib/lxc/Alist/rootfs
lxc.uts.name = Alist

# Network configuration
lxc.net.0.type = veth
lxc.net.0.link = vmbr0
lxc.net.0.flags = up

```

## 启动和进入后，配置一下源，并安装一些基础服务。
### 如果觉得这样重复性的动作太麻烦，可以配置一个基础的lxc
### 使用lxc-copy 进行克隆（复制）


```s
lxc-start Alist 
lxc-attach Alist
```

换源
```s
https://mirrors.bfsu.edu.cn/help/debian/
```

<img width="957" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/5f39eb90-1798-4bf1-a5ac-b19410f69ba1">

```s
vi /etc/apt/sources.list

```
<img width="761" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/488b858d-fb27-4a7f-b924-19082b0ceeb0">


安装基础应用


```s
apt update && apt upgrade -y && apt install -y  openssh-server nano cron curl wget apt-transport-https ca-certificates

```

## 配置SSHD

```s
nano /etc/ssh/sshd_config
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/51ad3f20-eb92-4141-a5a7-107099474312)

## 配置root密码
```s
passwd
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/c1d30130-4bfa-4a15-afd4-f579318367bf)


