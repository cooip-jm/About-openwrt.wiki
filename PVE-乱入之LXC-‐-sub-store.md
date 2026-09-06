# PVE乱入之 sub store
![telegram-cloud-photo-size-5-6062263024984636251-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/049c05c5-8707-4ba4-94c1-e04895501f9a)

# 克隆个debian ，纯lxc也可以使用这种方式
 
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/aeccc532-99d2-4ac4-a14b-4ad0e75b3336)


![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/28f92cdf-f8bf-41fc-a162-60567546b371)

# 体积比较大 咋们给它分大一点磁盘空间，纯lxc可忽略此步
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/7aca5aa3-1e34-4e17-87c7-cb5841c3d0cc)

## 为了方便实用，咋们可以给它固定个IP
<img width="737" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/1e53bd59-354a-4ca4-868d-a52ce338bc01">

# 启动 安装docker 官方一键部署
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/56cebf48-0608-482f-82ce-a476f168083b)


```s
curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun
```


## 三条命令完成部署
```s
curl -sSL https://sub-store-org.github.io/resource/ssm/install.sh | bash

ssm new

ssm new -i

```
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/fa7f13e5-e1e9-4ff0-8445-0515be0b9332)
<img width="609" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/c3a6b39a-58e1-4889-b936-1523b098fb3c">

## 安装部分结束

# 更新

## 前端

```

ssm update -n ssm-frontend

```

## 后端

```

ssm update

```

# 官方文档 可以自己研究

```s
https://xream.notion.site/Sub-Store-abe6a96944724dc6a36833d5c9ab7c87
```


```
https://github.com/sub-store-org/Sub-Store-Manager-Cli
```

## Sing-Box  Substore 模版

```
https://github.com/doyoman/doyo/tree/main/sing-box
```


![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/e5e5c3d6-5cac-4561-a436-2ce2db514ddb)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/f73d95e6-ae66-451a-a55f-ac02d14e1304)

![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/6f8b1356-c897-4735-9266-bedd5ad549c3)
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/7a2aeaf6-861d-4c44-8e3d-524ecde96bb0)
<img width="453" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/f431a57a-4d94-4fea-b4e3-030120bb4939">
![image](https://github.com/cooip-jm/About-openwrt/assets/78735965/4ca41c68-46c1-4073-880f-0933d31a6d1d)

<img width="632" alt="image" src="https://github.com/cooip-jm/About-openwrt/assets/78735965/d31a431e-041a-4b44-925a-b9b910e8e018">

![telegram-cloud-photo-size-5-6062263024984636202-y](https://github.com/cooip-jm/About-openwrt/assets/78735965/62019386-b39a-487e-b412-03718100bded)

# sing-box动态订阅配置完成


# 使用作者自有docker镜像

启用80前端和3000后端，lxc /root作为映射目录

## A方案

```

docker run -d --name sub-store --network host --restart always -v /root:/opt/app/data -e SUB_STORE_BACKEND_CRON="0 0 * * *" -e SUB_STORE_FRONTEND_BACKEND_PATH="/" -e SUB_STORE_FRONTEND_HOST="0.0.0.0" -e SUB_STORE_FRONTEND_PORT="80" -e SUB_STORE_DATA_BASE_PATH="/opt/app/data" -e SUB_STORE_BACKEND_API_HOST="0.0.0.0" -e SUB_STORE_BACKEND_API_PORT="3000" -i -t xream/sub-store:latest

```

## B方案

```

version: "3.8"
services:
  sub-store:
    image: xream/sub-store:latest
    container_name: sub-store
    network_mode: host
    restart: always
    volumes:
      - /root:/opt/app/data
    environment:
      - SUB_STORE_BACKEND_CRON=0 0 * * *
      - SUB_STORE_FRONTEND_BACKEND_PATH=/
      - SUB_STORE_FRONTEND_HOST=0.0.0.0
      - SUB_STORE_FRONTEND_PORT=80
      - SUB_STORE_DATA_BASE_PATH=/opt/app/data
      - SUB_STORE_BACKEND_API_HOST=0.0.0.0
      - SUB_STORE_BACKEND_API_PORT=3000
    stdin_open: true
    tty: true
```


### 又或者
Sub-Sore
compose.yaml 前端80，后端3000
```
services:
    sub-store:
        stdin_open: true
        tty: true
        restart: always
        environment:
            - HOST=0.0.0.0
            - PORT=9876
            - SUB_STORE_BACKEND_API_PORT=3000
            - SUB_STORE_FRONTEND_PORT=80
            - SUB_STORE_BACKEND_API_HOST=0.0.0.0
            - SUB_STORE_FRONTEND_HOST=0.0.0.0
            - SUB_STORE_FRONTEND_BACKEND_PATH=/
            - SUB_STORE_CORS_ALLOWED_ORIGINS=*

        volumes:
            - /root/sub-store-data:/opt/app/data
        container_name: sub-store
        image: xream/sub-store
        network_mode: host
```


### 与之配合的watchtower compose.yaml

```
services:
    watchtower:
        container_name: watchtower
        restart: always
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
        image: ghcr.io/nicholas-fedor/watchtower:latest
        command: --cleanup -i 7800 --warn-on-head-failure never -c sub-store
```
