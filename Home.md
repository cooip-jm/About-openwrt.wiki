# 单lxc (a) VS PVE CT(b)

a 牵绊少，需要较多的Linux 基础，

资源占用极少，部署简易，宿主系统选择面宽泛


b，受PVE厂家限制，只能跟随升级，宿主限定Debian，

arm版只能自己编译或者使用非官方包，操作简单，能快速上手。需要至少2G内存


手里有垃圾设备不舍得扔且贪玩的可以试着玩玩lxc，一不小心就玩成了高手

# TG群
```s
https://t.me/openwrt_flippy
```

# Flippy_Openwrt 频道 / armbian/openwrt arm linux内核 


[@openwrt_flippy](https://t.me/openwrt_flippy)


# Armbian ophub仓库地址

```
https://github.com/ophub/amlogic-s9xxx-armbian/releases
```
=======================================================
## 预计会写下面的东西
## 基于armbian的的电视盒子

# 通过lxc实现all in one

## [LXC-openwrt](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%BA%8C%E6%AD%A5%E2%80%90%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E2%80%90LXC#%E7%AC%AC%E4%BA%8C%E4%B8%AAlxc-openwrt)

## [Mihomo](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%BA%8C%E6%AD%A5%E2%80%90%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E2%80%90LXC#%E5%88%9B%E5%BB%BA%E7%AC%AC%E4%B8%80%E4%B8%AAlxc)

## [官方openwrt rootfs ](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%BA%8C%E6%AD%A5%E2%80%90%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E2%80%90LXC#%E7%AC%AC%E4%B8%89%E4%B8%AAlxc-%E8%87%AA%E5%AE%9A%E4%B9%89openwrt)

## [AdGuard](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%B8%89%E6%AD%A5-%E7%AE%80%E7%AE%80%E5%8D%95%E5%8D%95%E7%9A%84%E9%80%9A%E8%BF%87lxc%E5%AE%89%E8%A3%85%E4%B8%AAAdguardhome) 

## [套娃安装Docker环境](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E5%9B%9B%E6%AD%A5-%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90LXC%E5%A5%97%E5%A8%83Docker)

Alist 

Apple时间机器

DDNS+V6


# armtvbox All in one

## 替代镜像 有时候mirrors.tuna.tsinghua.edu.cn/lxc-images偶尔会不那么靠谱的时候，可以切换一下替代镜像

```
mirrors.tuna.tsinghua.edu.cn/lxc-images
```

<img width="574" alt="image" src="https://github.com/user-attachments/assets/b0e2748f-146a-4973-adb2-16270a685ef2">

[openwrt](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%BA%8C%E6%AD%A5%E2%80%90%E5%BC%80%E5%A7%8B%E9%83%A8%E7%BD%B2LXC%E7%8E%AF%E5%A2%83%E4%BB%A5%E5%8F%8Amihomo%E3%80%81openwrt#%E7%AC%AC%E4%B8%89%E4%B8%AAlxc-%E8%87%AA%E5%AE%9A%E4%B9%89openwrt)

<img width="655" alt="image" src="https://github.com/user-attachments/assets/1ec92277-9336-4076-9ad7-ac54ad79e239">

```
lxc-create --name fedora --template download -- --dist fedora --release 40 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666000-x](https://github.com/user-attachments/assets/a4822e52-ff55-4be6-b18d-58c88921038e)
```
lxc-create --name almalinux --template download -- --dist almalinux --release 9 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666001-y](https://github.com/user-attachments/assets/b6e3d66c-9e0a-4671-a568-e042d0e2d08b)

```
lxc-create --name tumbleweed --template download -- --dist opensuse --release tumbleweed --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```
![telegram-cloud-photo-size-5-6246739115957666002-x](https://github.com/user-attachments/assets/d1343574-ceb6-437d-bc07-d88a955cbc7f)

```
lxc-create --name opensuse --template download -- --dist opensuse --release 15.6 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666003-x](https://github.com/user-attachments/assets/65b53a83-05b1-4a1a-8c49-6fba742b7cce)

```
lxc-create --name rockylinux --template download -- --dist rockylinux --release 9 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```


![telegram-cloud-photo-size-5-6246739115957666004-x](https://github.com/user-attachments/assets/18fbe9ca-cd01-4c9c-b304-1dec42f9f4e2)

```
lxc-create --name openeuler --template download -- --dist openeuler --release 24.03 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666005-x](https://github.com/user-attachments/assets/356869fc-ee06-4d77-a268-063a9fa8a46e)

```
lxc-create --name alpine --template download -- --dist alpine --release 3.20 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```


![telegram-cloud-photo-size-5-6246739115957666006-x](https://github.com/user-attachments/assets/45524cbb-3d84-4009-b475-a27eebac3082)

```
lxc-create --name alt --template download -- --dist alt --release p10 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```


![telegram-cloud-photo-size-5-6246739115957666007-y](https://github.com/user-attachments/assets/04c01bc5-3a4a-4e72-805d-2fe9cb342a5e)


![telegram-cloud-photo-size-5-6246739115957666008-x](https://github.com/user-attachments/assets/ac1db68f-20b4-435f-9a5a-25aecde3fdf3)
```
lxc-create --name debian --template download -- --dist debian --release trixie --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666026-x](https://github.com/user-attachments/assets/8e4900e4-a892-47ca-aa05-40f4d25ce028)

```
lxc-create --name archlinux --template download -- --dist archlinux --release current --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666025-x](https://github.com/user-attachments/assets/c8384d35-ef85-4315-bbac-51a8907f7347)

```
lxc-create --name centos --template download -- --dist centos --release 9-Stream --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```

![telegram-cloud-photo-size-5-6246739115957666050-x](https://github.com/user-attachments/assets/96cf232a-5898-4959-8c59-96152a24c1b9)

```
lxc-create --name nixos --template download -- --dist nixos --release 24.05 --arch arm64 --server mirrors.tuna.tsinghua.edu.cn/lxc-images
```
