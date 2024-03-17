# 在openwrt里先配置需要使用的标签
## 根据自己实际情况分配,配合Adguard一同食用，味道更佳

```s
vi /etc/config/dhcp
```
![telegram-cloud-photo-size-5-6316386868270316263-x](https://github.com/cooip-jm/About-openwrt/assets/78735965/eed1f372-9ae4-4793-a75f-e9ae2d9be847)

# 下面是举例

```s
config tag 'direct'
        list dhcp_option '3,192.168.0.2'
        list dhcp_option '6,192.168.0.11'

config tag 'mihomo'
        list dhcp_option '3,192.168.0.19'
        list dhcp_option '6,192.168.0.11'

config tag 'proxyV4only'
        list dhcp_option '3,192.168.0.19'
        list dhcp_option '6,192.168.0.12'

config tag 'directV4only'
        list dhcp_option '3,192.168.0.2'
        list dhcp_option '6,192.168.0.12'

config tag 'singboxfakeV6'
        list dhcp_option '3,192.168.0.18'
        list dhcp_option '6,192.168.0.11'

config tag 'singboxV4only'
        list dhcp_option '3,192.168.0.18'
        list dhcp_option '6,192.168.0.12'
```

# 回到openwrt 配置需要绑定的LXC mac

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/295b3753-35f4-4515-ab9b-142f7a5ffed4)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/52275395-5b99-4daf-83d7-9bac76ec6cb5)

# lxc的mac地址在各自的配置文件里，或者在lxc中通过ip a查看
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/60e8cfdf-269d-4c10-9ca2-6b87a9e26ed9)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/64c6dae9-ff63-49f7-aa8b-df3ba176c130)

<img width="588" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/2d086fb0-2038-4fbd-8fff-8cfb558713cd">


