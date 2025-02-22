# 由于Armbian上游移除ifupdown(ifupdown2) 导致配置PVE/LXC失联
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/e2a7e842-93e3-4a03-80e0-5d7286c2c680)
## 原文
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/2f5c48f4-06d1-482b-be20-8649cfaff823)

```
https://github.com/search?q=repo%3Aarmbian%2Fbuild+netplan&type=pullrequests
https://github.com/armbian/build/pull/6756
```
# 由于新版Armbian全面转向采用NetworkManager/systemd-networkd
# 将导致需要使用ifupdown(ifupdown2)配置的LXC和PVE的配置教程失效、设备失联

# 解决办法

##  安装Armbian后 (Arm PVE仅限Debian)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/5606fabe-5d91-4a96-8e71-06293c2ead3f)

## [下载和安装Armbain](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%B8%80%E6%AD%A5-%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E9%87%8D%E7%94%9F%E8%AE%B0-N1%E2%80%90lxc%E2%80%90all%E2%80%90in%E2%80%90one#%E6%89%BE%E5%88%B0%E5%92%8C%E4%BD%A0%E8%AE%BE%E5%A4%87%E5%9E%8B%E5%8F%B7%E5%AF%B9%E5%BA%94%E7%9A%84%E9%95%9C%E5%83%8F)

# Arm PVE 安装步骤  

## 安装 ifupdown2及一些工具

```
apt update && apt install ifupdown2 resolvconf bridge-utils lm-sensors -y
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/64625219-d068-4083-ae2d-ebc6f3d25a11)


## 配置网络
```
nano /etc/network/interfaces ##内容和以前的写法一样
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/28d74516-7f6e-438b-a7c2-127b778be415)


### [参考-配置网络](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%B8%80%E6%AD%A5-%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E9%87%8D%E7%94%9F%E8%AE%B0-N1%E2%80%90lxc%E2%80%90all%E2%80%90in%E2%80%90one#%E9%85%8D%E7%BD%AE%E7%BD%91%E7%BB%9C)

```
https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%B8%80%E6%AD%A5-%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E9%87%8D%E7%94%9F%E8%AE%B0-N1%E2%80%90lxc%E2%80%90all%E2%80%90in%E2%80%90one
```


## 禁用这两类网络服务 (可以全部都执行)
```
systemctl disable systemd-networkd
systemctl disable systemd-networkd.socket
systemctl disable NetworkManager
```

## 启用新的网络配置
```
systemctl enable networking
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/30d76817-e24b-45d8-b1e3-b3d974df2182)


# 检查好配置后重启
```
reboot
```
# 必须重启，不然网络不生效


# 一键308 PVE
## 重启后
```
armbian-software
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/8dfe817d-81eb-4afd-8c14-b15213e0ce45)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/7e73cd08-f843-480b-b976-5dc0d83287d0)

## 输入308一键安装PVE

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/283cc473-1047-4138-9e2d-0f11e553b0d9)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/2791aec7-c800-4a1b-ba44-3c3ea6fea52f)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/2f3524a8-dafb-4be5-a936-142d9ccbb9ca)
## 安装完成



### 先编辑在这里，有空再单独成篇

# 内核更新之Flippy编译内核
## 更新频道 
```
https://t.me/openwrt_flippy
```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/5da4f02b-b2c5-4c59-843f-67e628dd3929)

## 在放最新内核4个压缩文件的目录中执行
```
armbian-update
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/933d9352-126c-43e4-ae9c-7ffe259865de)

# ARM PVE群
‘’’
https://t.me/hk1boxpve
‘’’
