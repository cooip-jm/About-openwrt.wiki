# Debian /Ubuntu /alpine均可
## 下面只以Debian举例，alpine 使用openrc 有些许不同，自行搜索解决办法

```s
apt install qbittorrent-nox -y
nano /etc/systemd/system/qbittorrent-nox.service
systemctl daemon-reload
systemctl enable qbittorrent-nox
systemctl start qbittorrent-nox
systemctl status qbittorrent-nox
```

## qbittorrent-nox.service 内容

```s
[Unit]
Description=qBittorrent-nox
After=network.target
[Service]
User=root
Type=forking
RemainAfterExit=yes
ExecStart=/usr/bin/qbittorrent-nox -d --webui-port=80
[Install]
WantedBy=multi-user.target
```

## 浏览器http://IP   登陆即可
## 原始用户名admin密码adminadmin
<img width="337" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/0796dc70-a294-485b-8069-5aa0424fa3fc">


![telegram-cloud-photo-size-5-6059678678738123561-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/bfb82889-831f-41aa-8053-273e56a97bc7)
