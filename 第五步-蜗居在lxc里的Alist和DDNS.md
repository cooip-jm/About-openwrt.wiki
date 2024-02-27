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


# 找一个花钱or不花钱的域名
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/253126b4-33b7-4073-8f6a-758e4fa59878)

## 拿到Token后 测试一下
```s
curl http://v6.sync.afraid.org/u/你的token/
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/64ea910b-ba59-4ebf-80e1-e09a2a4140d3)

## 把它写入crontab
```s
crontab -e
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/f8f22b45-a2d0-43fc-b281-834953f68404)
<img width="251" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/304e8868-503f-4b5c-a7cd-6d9b098428f8">

### 具体时间自己写，上面例子是每5分钟上传一次。


# 接下来部署Alist
## 官方Wiki有一键脚本，能偷懒当然偷懒
### 喜欢手搓的，自行按照Wiki研读
```s
https://alist.nn.ci/zh/guide/install/script.html
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/a6bce186-684a-4b80-bb03-9f7e8492cb06)

```s
curl -fsSL "https://alist.nn.ci/v3.sh" | bash -s install
```

<img width="549" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/2dd316eb-f60c-4ee0-a9b6-f8a6c0865722">

## 根据提示，它给了一个乱七八糟的密码就用它吧
<img width="498" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/660ca199-e3f4-4404-9b79-4046f47a80ef">


## 等域名解析成功，在浏览器访问你的域名:5244
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/ace7ad87-0c7e-4f04-b7e3-cc0918c5701a)

<img width="1073" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/cb4fda04-d38a-4f70-94cb-61562069b78f">


## 获取本机IP V6 方法

```s
ip a | grep 2408 |awk '{print $2}' | cut -d'/' -f1 | sed -n '1p'  ###联通
ip a | grep 2409 |awk '{print $2}' | cut -d'/' -f1 | sed -n '1p'  ###移动
ip a | grep 240e |awk '{print $2}' | cut -d'/' -f1 | sed -n '1p'  ###电信
```

## Curl 上报方式

```s
curl "http://上报地址&token=ABCefsaaafd&$(ip a | grep 2409 |awk '{print $2}' | cut -d'/' -f1 | sed -n '1p')"  ###按照服务商格式自行修改
```

### 额外的

```s
API v2 supports these four URLs:

https://sync.afraid.org/u/<record-token>/?ip=<address>
https://sync.afraid.org/u/?u=<user>&p=<password>&h=<hostname>&ip=<address>
https://<user>:<password>@sync.afraid.org/u/?h=<hostname>&ip=<address> (basic auth)
https://<user>:<password>@sync.afraid.org/nic/update/?hostname=<hostname>&myip=<address> (basic auth)
sync.afraid.org only has an A record. To reach the update service via IPv6 you have to use v6.sync.afraid.org. Both hosts can update both record types (A or AAAA); the only difference is the auto-detected IP address if the &ip= query parameter is left out.

```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/50e2a6e2-5a11-4e5a-b0fd-26757c0f9b8f)



### 样例
```s
https://v6.sync.afraid.org/u/<record-token>/?ip=$(ip a | grep 2408 |awk '{print $2}' | cut -d'/' -f1 | sed -n '1p')"
```

## 在cron里配置alist的自动更新
添加 每天凌晨3点5分更新一次
```s
5 3 * * * curl -fsSL "https://alist.nn.ci/v3.sh" | bash -s update
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/0972870c-e007-4006-b037-279a4f5c05cf)

# 到这里就结束了

## 更多的操作，可以打开脑洞，IPV6资源很丰富，是LXC的绝配