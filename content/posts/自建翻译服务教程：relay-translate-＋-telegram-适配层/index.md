+++
title = "自建翻译服务教程：relay-translate ＋ Telegram 适配层"
date = 2026-12-03T16:17:21+08:00
draft = false
tags = []
categories = []
+++

# 自建翻译服务教程：relay-translate ＋ Telegram 适配层

> 目标：用一台小服务器自建一个**免 Key 的翻译服务**，并让 Telegram 客户端（tdesktop 系 fork）的内置翻译也用上它，得到干净、无前缀杂质的译文。
> 全程 Docker 部署，服务只绑本机端口，对外走 Cloudflare Tunnel，不裸奔公网。

## 最终效果

- `https://translate.你的域名` —— 翻译服务网页版，浏览器打开就能用；
- `https://translate.你的域名/translate` —— DeepLX 协议接口，沉浸式翻译、陪读蛙（readfrog）、Pot 等填上就能用；
- `https://translate.你的域名/v1` —— OpenAI 兼容接口；
- Telegram 客户端里点翻译，译文来自自己的服务，多引擎自动切换，且是**干净的纯文本译文**（不再有 `[0]` 这类前缀杂质）。

## 架构

```
Telegram 客户端 ──GET 纯文本──▶ tg.你的域名（Cloudflare Tunnel）
                                   │
                                   ▼
                        适配层 adapter（127.0.0.1:3101）
                        GET 进 → POST 出 → 只回纯文本
                                   │
                                   ▼
                        relay-translate（127.0.0.1:3100）
                        DeepLX / OpenAI 双协议
                                   │
                                   ▼
              微软 / 火山 / Google / Bilibili 免费通道（自动切换）
```

为什么需要中间那层「适配层」，是本教程的关键，先说清原理：

- Telegram 的自定义翻译模板（`translate-url-template`）只支持 **GET 请求**，且响应只认两种格式：**纯文本**或 **Google 分段 JSON**；
- relay-translate 返回的是 **DeepLX 风格的结构化 JSON**（`{"code":200,"data":"译文","translations":[…]}`）；
- 结构化 JSON 落进 Telegram 的解析器，会走「把所有字符串字段收集起来拼接」的启发式——译文会被重复拼接，还会混进 `ok`、`microsoft` 之类的字段值。这正是换用公共 DeepLX 端点时译文带怪前缀的根源；
- 所以适配层只做一件事：**GET 进、POST 调 relay、只把译文字段以纯文本吐回去**。客户端零改代码、零重新编译。

## 准备

- 一台 Linux 服务器（1 核 1G 就够，本文用 Ubuntu + Docker Compose）；
- 一个域名，DNS 在 Cloudflare，并已建好一条 Cloudflare Tunnel（没有隧道也可以用 Nginx/Caddy 反代，原理相同，本文以隧道为例）；
- 子域名规划两个：`translate.` 给翻译服务本体，`tg.` 给适配层。

## 第一步：部署 relay-translate（翻译服务本体）

项目地址：https://github.com/firice/relay-translate ——免 Key 的翻译中转，聚合多家免费通道自动切换，同时提供 DeepLX 与 OpenAI 两种协议。

```bash
git clone https://github.com/firice/relay-translate
cd relay-translate
```

官方的 ghcr 镜像默认是私有的、拉不下来，所以走源码构建。先把端口改成只绑本机：

```bash
sed -i 's/- "3100:3100"/- "127.0.0.1:3100:3100"/' docker-compose.yml
```

构建并启动：

```bash
docker compose up -d --build
```

验证（健康检查 + 实测一发英译中）：

```bash
curl http://127.0.0.1:3100/healthz
curl -s -X POST http://127.0.0.1:3100/translate \
  -H 'Content-Type: application/json' \
  -d '{"text":"Hello, world! This is a test.","source_lang":"EN","target_lang":"ZH"}'
```

返回 `{"code":200,…,"data":"你好，世界！…"}` 即本体就绪。

可选设置（写在 `docker-compose.yml` 的 environment 里）：`ACCESS_TOKEN` 设了之后调用要带令牌，留空为公开；`DEFAULT_TARGET_LANG` 默认目标语言（默认简体中文）；`FALLBACK_ORDER` 通道切换顺序。

## 第二步：部署适配层（给 Telegram 用）

在服务器上新建目录 `~/relay-adapter`，放三个文件。

**adapter.js**（无第三方依赖，Node 20）：

```js
// Telegram 翻译适配层：GET 进、纯文本出
// 入口：GET /translate?q=<原文>&f=<源语言>&t=<目标语言>
// 后端：POST relay-translate 的 /translate（DeepLX 协议），只取译文字段回纯文本
const http = require('http');

const PORT = parseInt(process.env.PORT || '3101', 10);
const HOST = process.env.HOST || '127.0.0.1';
const RELAY_URL = process.env.RELAY_URL || 'http://127.0.0.1:3100/translate';
const TIMEOUT_MS = parseInt(process.env.TIMEOUT_MS || '30000', 10);

function normalizeSource(code) {
  const c = String(code || 'auto').trim().toLowerCase();
  if (!c || c === 'auto') return 'auto';
  return c.toUpperCase();
}

function normalizeTarget(code) {
  const c = String(code || 'zh').trim().toLowerCase();
  if (c === 'zh' || c.startsWith('zh-')) return 'ZH';
  return c.toUpperCase();
}

async function callRelay(q, f, t) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), TIMEOUT_MS);
  try {
    const r = await fetch(RELAY_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        text: q,
        source_lang: normalizeSource(f),
        target_lang: normalizeTarget(t),
      }),
      signal: ctrl.signal,
    });
    const j = await r.json().catch(() => null);
    if (!r.ok || !j || j.code !== 200 || typeof j.data !== 'string') {
      throw new Error('relay ' + r.status + (j && j.message ? ': ' + j.message : ''));
    }
    return j.data;
  } finally {
    clearTimeout(timer);
  }
}

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, 'http://localhost');
  if (url.pathname === '/healthz') {
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('ok');
    return;
  }
  if (url.pathname !== '/translate') {
    res.writeHead(404, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('not found');
    return;
  }
  const q = url.searchParams.get('q') || '';
  const f = url.searchParams.get('f') || 'auto';
  const t = url.searchParams.get('t') || 'zh';
  if (!q) {
    res.writeHead(400, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('');
    return;
  }
  try {
    const text = await callRelay(q, f, t);
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end(text);
  } catch (e) {
    console.error('translate failed:', e.message);
    res.writeHead(502, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('翻译失败');
  }
});

server.listen(PORT, HOST, () => {
  console.log(`relay-adapter listening on ${HOST}:${PORT}, relay=${RELAY_URL}`);
});
```

**Dockerfile**：

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY adapter.js .
EXPOSE 3101
CMD ["node", "adapter.js"]
```

**docker-compose.yml**（用 host 网络，容器直接访问宿主机的 127.0.0.1:3100，自己也只绑 127.0.0.1）：

```yaml
services:
  adapter:
    build: .
    image: relay-adapter:latest
    container_name: relay-adapter
    restart: unless-stopped
    network_mode: host
    environment:
      HOST: "127.0.0.1"
      PORT: "3101"
      RELAY_URL: "http://127.0.0.1:3100/translate"
```

启动并实测：

```bash
cd ~/relay-adapter
docker compose up -d --build
curl http://127.0.0.1:3101/healthz
curl -s "http://127.0.0.1:3101/translate?q=Hello%20world%2C%20this%20is%20a%20test.&f=en&t=zh"
```

最后一行**只返回一行纯中文**（没有 JSON、没有字段名），适配层就通了。

## 第三步：用 Cloudflare Tunnel 暴露出去

编辑隧道配置 `/etc/cloudflared/config.yml`，在 ingress 的 404 兜底行**之前**加两段：

```yaml
  - hostname: translate.你的域名
    service: http://localhost:3100
  - hostname: tg.你的域名
    service: http://localhost:3101
```

```bash
sudo systemctl restart cloudflared
```

再去 Cloudflare 控制台，给 `translate.` 和 `tg.` 两个子域名各加一条指向本隧道的 CNAME 记录（与已有隧道子域名相同的加法）。

验证：浏览器打开 `https://translate.你的域名` 应出现翻译页面；`curl "https://tg.你的域名/translate?q=Hello&f=en&t=zh"` 应返回纯中文。

## 第四步：客户端配置

### Telegram 桌面客户端（tdesktop 系）

1. 完全退出客户端（托盘退出）；
2. 打开 `tdata/experimental_options.json`，写入（或修改）这一行：

```json
{"translate-url-template": "https://tg.你的域名/translate?q=%q&f=%f&t=%t"}
```

3. 重启客户端，找一条英文消息点翻译——译文应为干净中文，无任何前缀杂质。

回滚：删掉这个 json 文件、重启，即回到原来的翻译通道。

> 占位符说明：`%q` 是原文（已百分号编码）、`%f` 是源语言、`%t` 是目标语言二字码——这正是适配层入口的参数名，两边是按这个约定对齐的。

### 其他客户端（直接用 relay，不经适配层）

| 客户端 | 填法 |
|---|---|
| 沉浸式翻译 | 服务选 DeepLX，地址 `https://translate.你的域名/translate`；或选 OpenAI 兼容，BaseURL 填 `https://translate.你的域名/v1` |
| 陪读蛙 readfrog | 同上 |
| Pot / KISS / Bob | DeepL 自定义接口 `https://translate.你的域名/v2/translate`，密钥随便填 |
| NextChat / LobeChat | OpenAI 接口，BaseURL `https://translate.你的域名/v1` |

## 验收清单

- [ ] `curl 127.0.0.1:3100/healthz` 正常，POST /translate 返回 `code:200` 且 data 是译文
- [ ] `curl 127.0.0.1:3101/translate?q=…` 只返回纯文本译文一行
- [ ] `https://translate.你的域名` 网页可打开
- [ ] `https://tg.你的域名/translate?q=Hello&f=en&t=zh` 返回纯中文
- [ ] Telegram 里翻译一条英文消息，译文干净无前缀
- [ ] 服务器上 `ss -tlnp | grep -E '3100|3101'` 两个端口都只绑 127.0.0.1（公网扫不到）

## 排障

| 现象 | 查哪里 |
|---|---|
| 适配层返回「翻译失败」(502) | relay 本体不通：先 `curl 127.0.0.1:3100/healthz`，再 `docker logs relay-translate` 看哪个上游通道报错 |
| 某个引擎总失败 | 免费通道对机房 IP 偶有限流，relay 会自动切下一个通道（`FALLBACK` 默认开），一般不用管；全挂再看日志 |
| Telegram 译文又出现字段拼接 | 模板指到了 relay 本体（3100）而不是适配层（3101/tg 子域名）；或改完 json 没完全退出客户端重启 |
| 子域名打不开 | 隧道 ingress 顺序：新加的两段必须在 404 兜底行**之前**；改完要 restart cloudflared；DNS 的 CNAME 有没有加 |
| 3100/3101 端口被占 | 换端口时 relay 的 `PORT`、适配层的 `RELAY_URL`、隧道 service 三处要一起改 |

## 日常维护

- 更新 relay：`cd ~/relay-translate && git pull && docker compose up -d --build`
- 更新适配层：改 `adapter.js` 后 `cd ~/relay-adapter && docker compose up -d --build`
- 两个服务都无状态、无数据落盘，备份只需保存 `~/relay-translate` 与 `~/relay-adapter` 两个目录和隧道配置。

## 说明

- relay-translate 用的是各家公开的免费通道，没有 SLA，偶发抽风靠多通道自动切换兜底；仅供个人学习自用，请遵守各上游服务条款。
- 本教程的实际部署（2026-12-03）：服务器为腾讯云首尔轻量（2 核 2G），relay 与适配层各一个小容器，与青龙、freebie-radar 等服务共存，资源占用可忽略。
