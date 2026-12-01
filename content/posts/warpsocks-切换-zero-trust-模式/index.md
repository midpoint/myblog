+++
title = "warpsocks 切换 Zero Trust 模式"
date = 2026-12-01T11:37:44+08:00
draft = false
tags = []
categories = []
+++

https://github.com/DejavuMoe/warpsocks
# warpsocks 切换 Zero Trust 模式

## 1. 开通 Zero Trust

Cloudflare 后台左侧进 **Zero Trust**，设一个 team name（就是 `<team>.cloudflareaccess.com` 里的 `<team>`），选 **Free** 套餐。

## 2. 创建 Service Token

Access controls → Service credentials → **Create Service Token**，名字随便写。  
保存弹出的 **Client ID**（以 `.access` 结尾）和 **Client Secret**，Secret 只显示一次。

## 3. 创建策略

Access controls → Policies → **Add a policy**：

- Action：**Service Auth**
- Include → **Service Token** → 选刚才的 token

## 4. 允许设备注册

Team & Resources → Devices → Management → Device enrollment permissions → **Manage**，加入第 3 步的策略并保存。  
设备配置文件里的隧道协议保持 **WireGuard**。

## 5. 在 VPS 上切换

```
cd ~/warpsocks
docker exec warpsocks warpsocks unregister   # 注销旧的 consumer 设备
docker compose down
rm -f data/identity.json
```

编辑 `.env`：

```
WARP_MODE=zerotrust
ZT_TEAM=你的team
ZT_CLIENT_ID=xxxx.access
ZT_CLIENT_SECRET=xxxx
# 删掉或注释 WARP_LICENSE
```

启动并检查：

```
docker compose up -d
docker exec warpsocks warpsocks status
docker exec warpsocks warpsocks healthcheck
```

trace 输出里看到 `warp=on` 就成了；`gateway=off` 是正常的，没配 Gateway 策略就是这样。

## 6. 顺手停掉自动换 key 脚本

Zero Trust 模式不用 WARP+ key，把之前的 cron 删掉，不然它会一直报不是 plus。

测试结果：
mj@u233:~/aicode/warpsocks$ curl -x socks5h://127.0.0.1:1080 https://www.cloudflare.com/cdn-cgi/trace
fl=1256f179
h=www.cloudflare.com
ip=2a09:bac1:1980:10::4e8:cc
ts=1796096308.000
visit_scheme=https
uag=curl/8.5.0
colo=LAX
sliver=none
http=http/2
loc=CN
tls=TLSv1.3
sni=plaintext
warp=plus
gateway=off
rbi=off
kex=X25519