# 无聊的折腾之—— lxc中的跨架构KVM虚拟机
## 就像这个标题一样，用了LXC发现设备资源不能“满负荷”，那么给它“加加担子”
### KVM 资料来自Flippy仓库KVM教学材料
### 咱们活学活用，把它放进LXC里面试试，看能不能让盒子“担子多挑一些”
```s
https://github.com/unifreq/openwrt_packit/blob/master/files/qemu-aarch64/qemu-aarch64-readme.md
```

## 为了减少每次都修改网卡的vmbr0 手动改一下默认模板,自己也可以往里面加点别的料
```s
nano /etc/lxc/default.conf
```

# 首先要确保lxc整正确挂载KVM
## 配置文件中加入
```s
# /dev/kvm
lxc.cgroup2.devices.allow = c 10:232 rwm
lxc.mount.entry = /dev/kvm dev/kvm none bind,create=file
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/de13d9f2-56e2-410d-9da3-169b8ee9d572)
### 有多网卡需求的，可以在配置中多开几个网卡

## 启动后，在lxc中，按照F大的教程，添加QEMU相关的环境和工具
```s
sudo apt-get install -y gconf2 qemu-system-arm qemu-system-x86_64 qemu-utils qemu-efi ipxe-qemu libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager seabios vgabios gir1.2-spiceclientgtk-3.0 xauth 
```

