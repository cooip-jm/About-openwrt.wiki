# [基本和Mihomo配置差不多](https://github.com/cooip-jm/About-openwrt/wiki/%E7%AC%AC%E4%BA%8C%E6%AD%A5%E2%80%90%E7%94%B5%E8%A7%86%E7%9B%92%E5%AD%90%E2%80%90LXC#%E5%88%9B%E5%BB%BA%E7%AC%AC%E4%B8%80%E4%B8%AAlxc)

## 官方Wiki
```s
https://sing-box.sagernet.org/zh/installation/package-manager/#_2
```
## 两步搞定，但是config.json需要自己好好弄弄
![telegram-cloud-photo-size-5-6262697917349477892-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/c6b5da6a-cd41-463c-b26f-d1d2e7607c75)
### sing-box 官方有一键脚本，systemd都给做完了😂自己搞定config.json就行

## 如要使用最新的Beta版（debian/ubuntu）使用这个脚本
```s
bash <(curl -fsSL https://raw.githubusercontent.com/cooip-jm/About-openwrt/main/sing-box-deb-install.sh)

```


### 具体参考
```s
https://github.com/Toperlock/sing-box-subscribe
```
<img width="1372" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/5c0130f3-0e64-4e8a-bc2a-7b8de90f6ff8">



## 有些优点
### 比如比较省内存
![telegram-cloud-photo-size-5-6262697917349477889-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/86f5f623-5bcd-4821-a794-b7f4745000f6)

### 可以蹭用mihomo的ui面板
![telegram-cloud-photo-size-5-6262697917349477884-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/b8bf0f16-777b-4728-8854-4879388c308e)

## 使用自定义模版生成订阅，顺便自己写个定时，更新最新的内核
![telegram-cloud-photo-size-5-6287324843212912550-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/86d3b496-ee73-470c-8686-f537bf508334)
<img width="406" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/312524af-9a16-4358-b3ed-2e73aa1e8ba9">


```s
6 */2 * * * cd ~/sub && python3 main.py
1 */3 * * * * bash <(curl -fsSL https://raw.githubusercontent.com/cooip-jm/About-openwrt/main/sing-box-deb-install.sh)
```

### 支持进出都配置协议

# 关于server端的玩法
```s
https://github.com/yonggekkk/sing-box_hysteria2_tuic_argo_reality
```

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/09414e1f-1ed4-43ca-9eeb-613c2ce41344)
