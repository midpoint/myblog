+++
title = "OpenHands 安装实录与重装手册"
date = 2026-11-20T09:58:29+08:00
draft = true
tags = []
categories = []
+++

# OpenHands 安装实录与重装手册

> 整理日期：2026-11-20。本文记录的是**本机实际装成的样子**（含全部踩坑与最终生效配置），用于备份、排障和日后重装照抄。与它配套的还有装前写的计划清单《openhands-install-checklist.md》；两者冲突时以本文为准。
>
> 当前状态：主体已装通并实测可用（新建对话、容器沙箱、Magpie 模型调用全线打通，2026-11-20 上午验收）。未完成：连接 GitHub 与 P0 首单验收（见第 9 步）、Node 升 24（见文末待办）。

## 0. 装在哪、长什么样

- 机器：Ubuntu 服务器 `u233`（Ubuntu 24.04，用户 `mj`），就是跑 Claude Code 的那台。**不要装首尔轻量机**（2G 内存不够）。
- 架构（记住这张图，排障全靠它）：

```
浏览器 ──SSH隧道──> Agent Canvas ingress :8000（宿主机）
                        │ 代理
                        ▼
                   外层 agent-server :18000（宿主机，uv 拉起的 Python 环境）
                        │ 每个对话创建一个容器
                        ▼
                   对话容器（镜像 ghcr.io/openhands/agent-server:latest-python）
                        │ LLM 请求发往 http://192.168.3.1:3425/v1
                        ▼
                   socat 转发（systemd: magpie-bridge，绑 docker0 网关 192.168.3.1:3425）
                        │ 转发到 127.0.0.1:3425
                        ▼
                   Magpie（宿主机进程，只绑 127.0.0.1:3425）──> DeepSeek 路由组 group/deepseek
```

- 版本快照（2026-11-20）：Agent Canvas / 宿主机 SDK **1.44.0**；沙箱镜像内 SDK **1.63.0**（latest-python 标签拉到的，比宿主机新，实测兼容）；Node **v22.23.3**（nvm，官方要求 24，待升）；Docker 正常运行（同机还跑着一个 new-api 容器，动 Docker 时别误伤它）。

## 1. 前置工具

```bash
# Node（官方要求 24；本机现为 nvm 的 22.23.3，能跑，升级方法见文末待办）
node -v
# uv（agent server 靠它拉 Python 包）
uv --version   # 没有时：curl -LsSf https://astral.sh/uv/install.sh | sh
# Docker（没有时）
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker
```

**Docker 组（必做，且生效方式有坑）：**

```bash
sudo usermod -aG docker $USER
getent group docker   # 输出里应有你的用户名，形如 docker:x:112:mj
```

组在**登录时**才进进程：改完必须彻底重新登录，且注意 tmux 的老会话/老服务器派生的窗口仍是旧组。临时救急是在启动 Canvas 的那个窗口里执行 `newgrp docker`（详见故障复盘第 3 条）。

## 2. 安装 Agent Canvas

```bash
npm install -g @openhands/agent-canvas
agent-canvas --version
```

说明：不写版本号时 npm 默认就装**最新版**（加不加 `@latest` 等价），所以首次安装装到的就是当时的最新版；本机 2026-11-19 装到的即当时最新的 1.44.0。只有锁定版本时才需要写 `@<版本号>`（如回滚、复现环境）。同理，沙箱镜像的 `latest-python` 标签也是跟最新走的。注意「最新」只在安装那一刻成立，之后上游发新版不会自动跟上，升级走第 13 节的流程。

⚠️ 不要照网上老教程装（`docker run` 拉 openhands 镜像、端口 3000、`SANDBOX_RUNTIME_CONTAINER_IMAGE`）——那是 1.0 之前的老架构，已过时。

## 3. 后端密钥（本人保管，不要发到任何聊天里）

```bash
mkdir -p ~/agent-canvas
openssl rand -hex 32 > ~/agent-canvas/key.txt
chmod 600 ~/agent-canvas/key.txt
```

## 4. FastAPI 钉版（本机必备补丁，别漏）

SDK 1.44.0 与 FastAPI ≥ 0.155 不兼容（原因见故障复盘第 1 条），启动前必须备好约束文件：

```bash
echo 'fastapi<0.155' > ~/agent-canvas/constraints.txt
```

上游把 `lte` 改成 `le` 发新版后，这个钉版就可以删掉。若钉版后仍报同样的崩溃，是 uv 复用了旧环境：`uv cache clean` 后重启一次。

## 5. 拉沙箱镜像（国内网络必做， ghcr 直拉基本不动）

对话容器镜像是 `ghcr.io/openhands/agent-server:latest-python`。注意：`/etc/docker/daemon.json` 里的 `registry-mirrors` **只加速 Docker Hub，对 ghcr.io 无效**。正确做法是走南京大学 GHCR 代理拉回、再改回原名，Docker 就会直接用本地这份：

```bash
docker pull ghcr.nju.edu.cn/openhands/agent-server:latest-python
docker tag ghcr.nju.edu.cn/openhands/agent-server:latest-python ghcr.io/openhands/agent-server:latest-python
docker images | grep agent-server   # 能看到即到位
```

附带（只对 Docker Hub 镜像有用）：`/etc/docker/daemon.json` 已配镜像站。改它之前先备份（`sudo cp /etc/docker/daemon.json /etc/docker/daemon.json.bak`），改完 `sudo systemctl restart docker`，并立刻 `docker ps` 确认 new-api 容器还在（不在就 `docker start new-api`）：

```json
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.1ms.run",
    "https://docker.1panel.live"
  ]
}
```

## 6. Magpie 桥（本机特有，决定容器能不能用上本地模型）

背景：Magpie 跑在宿主机上、只绑 `127.0.0.1:3425`；而 Docker 模式下真正调模型的是**对话容器**，容器里的 127.0.0.1 是它自己。所以要在宿主机上把「容器眼中的宿主机地址」转发到 Magpie：

```bash
# ① 查对话容器的网关 IP（＝容器眼中的宿主机）。本机 docker0 网段被配成 192.168.3.0/24，
#    网关即 192.168.3.1；换机器/重装时用这条命令重新查，不要照抄本机的值：
docker inspect <对话容器名> --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}'

# ② 临时验证（tmux 窗口前台跑，通了再做第 ③ 步固化）：
sudo apt install -y socat   # 没装才需要
socat TCP-LISTEN:3425,bind=192.168.3.1,fork,reuseaddr TCP:127.0.0.1:3425

# ③ 验证：从容器里应能拿到 200
docker exec <对话容器名> python3 -c "import urllib.request; print(urllib.request.urlopen('http://192.168.3.1:3425/v1/models', timeout=5).status)"
```

固化为 systemd 服务：先 Ctrl-C 停掉临时 socat，再写 `/etc/systemd/system/magpie-bridge.service`：

```ini
[Unit]
Description=Forward docker bridge gateway to Magpie 127.0.0.1:3425
After=network.target docker.service
Wants=docker.service

[Service]
ExecStart=/usr/bin/socat TCP-LISTEN:3425,bind=192.168.3.1,fork,reuseaddr TCP:127.0.0.1:3425
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now magpie-bridge
ss -tlnp | grep 3425
# 期望两行：127.0.0.1:3425 是 magpie 本人；192.168.3.1:3425 是 socat（root 进程，不带 sudo 看不到进程名，正常）
```

安全说明：转发只绑网桥网关这一个地址、不用 `0.0.0.0`，所以 Magpie 只对本机容器可见；192.168.3.1 在本机是 docker0 的地址（不是网卡的局域网地址），局域网其他设备摸不到。若以后 Docker 网络重建换了网关 IP，改单元里的 bind 地址、`daemon-reload`、`restart magpie-bridge` 即可。

## 7. 启动 Canvas（日常启动也照这段）

前提：当前窗口必须带 docker 组（重新登录后的新会话，或先 `newgrp docker`，用 `id` 确认输出里有 docker）。

```bash
tmux new -s canvas        # 已有会话则 tmux attach -t canvas
export LOCAL_BACKEND_API_KEY="$(cat ~/agent-canvas/key.txt)"
export UV_CONSTRAINT=~/agent-canvas/constraints.txt
export LITELLM_LOCAL_MODEL_COST_MAP=True   # 可选：省掉每次启动去 GitHub 拉价格表的重试噪音
OH_CONVERSATION_RUNTIME=docker agent-canvas --public
```

- `OH_CONVERSATION_RUNTIME=docker` 不能省：省略就是无沙箱模式，agent 对宿主机文件系统有完整权限。
- `--public` 配合后端密钥使用；8000 端口**永不裸奔公网**。
- `Ctrl-b` 再按 `d` 脱离 tmux；回看日志 `tmux attach -t canvas`。

访问（在自己电脑上）：

```bash
ssh -L 8000:localhost:8000 <这台服务器的地址>
# 保持窗口开着，浏览器打开 http://localhost:8000，首次按向导粘贴第 3 步的后端密钥
```

## 8. 配置模型（Settings → LLM，已生效的最终值）

| 字段 | 值 | 说明 |
|---|---|---|
| Custom Model | `openai/group/deepseek` | `openai/` 前缀不能省：LiteLLM 靠它选 OpenAI 兼容客户端；斜杠后必须与 Magpie 的模型 ID 完全一致（`curl 127.0.0.1:3425/v1/models` 可查，本机是路由组 `group/deepseek`） |
| Base URL | `http://192.168.3.1:3425/v1` | 容器视角的地址（经第 6 步的桥）。写 127.0.0.1 在 Docker 模式下必挂；这个网关 IP 宿主机自己也能访问，local 模式共用同一 Profile 没问题 |
| API Key | 按 Magpie 要求填 | Magpie 本地不校验时填任意非空值 |

验证：新建对话随便问一句，能正常回复即通。

## 9. 连接 GitHub + P0 验收（待完成）

- [ ] GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate：仓库只选 1 个测试仓库；权限给 Contents 读写、Pull requests 读写、Issues 读写（Metadata 必带）。令牌**本人粘贴**到 OpenHands 的 Settings → GitHub。
- [ ] P0 小单：选测试仓库开对话，派明确小活（如「在 README.md 末尾加一节 Test，写一句话说明这是 OpenHands 的验收提交，并开 PR」）。验收三点：能自己改文件、能开出 PR、diff 干净；最后**由本人审完再合并**——这道闸不交给自动化。

## 10. 机器重启后的恢复顺序

1. Docker 随开机自启（已 enable）；`systemctl status magpie-bridge` 确认桥在跑（已 enable 自启）；
2. Magpie 本人要已在跑（`ss -tlnp | grep 3425` 能看到 127.0.0.1 那行）；
3. SSH 登录（新会话天生带 docker 组）→ 按第 7 步在 tmux 里启动 Canvas；
4. 开 SSH 隧道，浏览器进界面验一眼。

## 11. 故障复盘（本次实际踩过的坑，按发生顺序）

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 向导 Add Backend 报 502；ingress 日志 `Proxy error -> http://127.0.0.1:18000: connect ECONNREFUSED`；启动器只报等 18000 超时 60 秒 | SDK 1.44.0 的 `bash_router.py` 给 FastAPI 的 `Query()` 传了 `lte=`（从来不是正式参数，正式的是 `le`，一直被当多余参数吞掉）；FastAPI 0.155.0 起多余参数直接抛 TypeError，uv 当天解析到 0.156.x，agent server 一导入就崩；Docker 模式下子进程 stderr 被吞，只剩超时假象 | 第 4 步的 UV_CONSTRAINT 钉 `fastapi<0.155`；或去掉 Docker 运行时启动一次，能直接看到子进程 traceback |
| 2 | 首次运行报 `litellm.BadRequestError: LLM Provider NOT provided. You passed model=group/deepseek` | LiteLLM 靠模型名 `/` 前的段认服务商，`group` 不是它认识的服务商 | 模型名加 `openai/` 前缀：`openai/group/deepseek`（第 8 步） |
| 3 | 新建对话报 `502: Could not create conversation container` | mj 不在 docker 组，agent server 以 mj 身份摸不到 `/var/run/docker.sock`（每条 docker 命令都要 sudo 就是信号；daemon 本身没事，同机 new-api 已跑 13 天）。变体：usermod 已生效（`getent` 查得到）但当前 shell 的 `id` 里没有 docker——tmux 服务器是加组前启动的，新窗口继承旧组 | `sudo usermod -aG docker $USER` + 彻底重登新开 tmux；或在启动窗口里 `newgrp docker` 后再启动（第 1、7 步） |
| 4 | 首次新建对话长时间「正在创建对话」、镜像迟迟不出现 | 沙箱镜像在 ghcr.io，国内直拉不动；daemon.json 的 registry-mirrors 对 ghcr 无效 | 第 5 步南大代理拉取 + retag |
| 5 | 对话能进但停在「思考」转圈约 2 分钟后报错；容器日志 `Cannot connect to host 127.0.0.1:3425`、LiteLLM 重试 5 次 | Base URL 按宿主机视角写了 127.0.0.1，但发请求的是容器；且 Magpie 只绑宿主机回环 | 第 6 步 socat 桥 + Base URL 改网关地址（第 8 步） |
| 6 | 启动日志里 LiteLLM 反复重试拉 `model_prices_and_context_window.json` | automation 服务去 raw.githubusercontent.com 拉价格表，本机到 GitHub 系出口不稳；它会自动回退本地备份，只影响费用估算新鲜度 | 无害可忽略；嫌吵就 export `LITELLM_LOCAL_MODEL_COST_MAP=True`（第 7 步） |

**无害警告清单（看到不用管）**：ingress 的 `MaxListenersExceededWarning`（Node 通用措辞，非真泄漏）；uvx 关于 `uvicorn is not provided by openhands-automation` 的提示；容器日志 `title LLM profile 'deepseek' not found`（自动回退用 agent 的 LLM 生成标题）；容器内偶发对 raw.githubusercontent.com 的 DNS 解析失败（Magpie 走 IP，不受影响）。

## 12. 常用排查命令

```bash
tmux attach -t canvas                       # 看启动器/外层日志（每行带时间戳，按分钟 grep 可捞整段堆栈）
docker ps                                   # 容器在不在（不带 sudo 能跑＝组没问题）
docker images | grep agent-server           # 沙箱镜像在不在
docker logs --tail 80 <对话容器名>           # 容器内层日志，LLM 报错看这里
ss -tlnp | grep -E '3425|8000'              # Magpie、桥、ingress 的监听状态
systemctl status magpie-bridge docker       # 桥与 Docker 的服务状态
curl -s http://127.0.0.1:3425/v1/models     # Magpie 本人是否活着、模型 ID 对不对
```

## 13. 更新 Agent Canvas 到最新版

更新只换程序：`~/.openhands` 里的设置与 LLM Profile、`~/agent-canvas/` 下的 key.txt 和 constraints.txt 都不受影响。步骤：

```bash
# 1. 记下当前版本（回滚时要用），并看一眼最新版是多少
agent-canvas --version
npm view @openhands/agent-canvas version

# 2. 停掉正在跑的 Canvas（tmux 窗口里 Ctrl-C，或 tmux kill-session -t canvas）

# 3. 更新。注意在跑 Canvas 的那个 Node 版本下执行——nvm 全局包按版本隔离，
#    若已切到 Node 24，就在 24 下装，不要在 22 下更
npm install -g @openhands/agent-canvas@latest
agent-canvas --version   # 确认版本号已变

# 4. 沙箱镜像也刷新到最新（仍走南大代理 + retag，命令见第 5 步）
docker pull ghcr.nju.edu.cn/openhands/agent-server:latest-python
docker tag ghcr.nju.edu.cn/openhands/agent-server:latest-python ghcr.io/openhands/agent-server:latest-python

# 5. 照第 7 步原样重启（环境变量一个不少），新建对话验一句能正常回复
```

注意两点：

- **FastAPI 钉版先保留**：照旧带 UV_CONSTRAINT 启动。若新版一切正常，再试着去掉约束启动一次——能起来说明上游已修好 `lte` 问题，可按文末待办把钉版正式移除；起不来就继续钉着。
- 新版首次启动会用 uv 重新解析 Python 包，慢一点正常；若报环境类的怪错，`uv cache clean` 后重启一次。

回滚（新版有问题时）：`npm install -g @openhands/agent-canvas@<第 1 步记下的版本号>`，再照第 7 步启动即可。

## 安全红线（长期生效）

- 8000 端口永不裸奔公网，只走 SSH 隧道；后端密钥只存 `~/agent-canvas/key.txt`（600），不进聊天、不进仓库。
- 只用 Docker 沙箱模式派活。
- GitHub 令牌先小权限、单仓库。
- PR 永远本人审完才合并。
- socat 桥只绑网桥网关地址，不绑 0.0.0.0。

## 待办尾巴

- [ ] 第 9 步：连 GitHub + P0 验收（做完 OpenHands 才算完整落地）。
- [ ] Node 22 → 24：`nvm install 24 && nvm alias default 24`，然后在 24 下**重装**全局包 `npm install -g @openhands/agent-canvas`（nvm 的全局包按版本隔离，不重装会找不到命令）。与当前故障无关，不急。
- [ ] 上游修复 `lte` 后：删 `~/agent-canvas/constraints.txt` 并去掉启动时的 UV_CONSTRAINT。
- [ ] agent-canvas 目前靠 tmux 常驻，机器重启不会自启，按第 10 步手动拉起；哪天嫌烦再改 systemd 服务。
