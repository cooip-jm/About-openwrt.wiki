## 之前已经演示过Debian，当然你也可以使用debian来完成接下来的动作

# 为了多角度的玩耍，这里使用Apline做演示

创建AdGuard alpine lxc

名字自己随便自定义，我这是为了演示方便。
(有人说

————能记住长名字并熟练的在键盘输入进去，可以有效防止老年痴呆，也不知道真假。。。)

```shell
lxc-create --name AdGuard --template download -- --dist alpine --release 3.19 --arch arm64 --server mirrors.bfsu.edu.cn/lxc-images
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/1cc684ea-4937-4f08-976d-ce4cc0148dac)

## 为了让这个AdGuard全局接管DNS，我们需要在配置文件中将它的IP配置为静态IP地址。

```shell
 nano /var/lib/lxc/AdGuard/config
```

具体IP根据自己情况而定
```shell


# Distribution configuration
lxc.include = /usr/share/lxc/config/common.conf
lxc.arch = linux64

# Container specific configuration
lxc.apparmor.profile = generated
lxc.apparmor.allow_nesting = 1
lxc.rootfs.path = dir:/var/lib/lxc/AdGuard/rootfs
lxc.uts.name = AdGuard

# Network configuration
lxc.net.0.type = veth
lxc.net.0.link = vmbr0
lxc.net.0.flags = up

```

进入并配置网络IP
```shell
lxc-start AdGuard
lxc-attach AdGuard
```
```s
vi /etc/network/interfaces
```

```s
####根据自己实际情况修改
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.168.6.111/24
    gateway 192.168.6.11
    hostname AdGuard
```

修改好后重启网络
```s
 /etc/init.d/networking restart
```

检查是否生效
```s
ip a
```

