+++
title = "如何验证Warp+账号是否有效"
date = 2026-12-01T10:40:01+08:00
draft = false
tags = []
categories = []
+++

我用 curl -x socks5h://127.0.0.1:20170 https://raw.githubusercontent.com/ircfspace/warpkey/main/plus/full 获取warp+的key，然后用 docker exec warpsocks warpsocks license key 来验证。下面是具体的脚本

```
#!/usr/bin/env bash
# 自动获取 WARP+ key 并绑定到 warpsocks
set -uo pipefail

FETCH_PROXY="socks5h://127.0.0.1:20170"   # 拉列表用的代理
WARP_PROXY="socks5h://127.0.0.1:1080"     # warpsocks 的 SOCKS 端口
KEY_URL="https://raw.githubusercontent.com/ircfspace/warpkey/main/plus/full"
TRACE_URL="https://www.cloudflare.com/cdn-cgi/trace"
CONTAINER="warpsocks"
MAX_TRY=20

warp_state() {
  curl -s -m 10 -x "$WARP_PROXY" "$TRACE_URL" | awk -F= '/^warp=/{print $2}'
}

if [[ "$(warp_state)" == "plus" ]]; then
  echo "已经是 WARP+，无需处理"
  exit 0
fi

keys=$(curl -fsSL -m 20 -x "$FETCH_PROXY" "$KEY_URL" \
  | tr -d '\r' \
  | grep -Eo '[A-Za-z0-9]{8}-[A-Za-z0-9]{8}-[A-Za-z0-9]{8}' \
  | sort -u | shuf)

if [[ -z "$keys" ]]; then
  echo "没拿到 key，检查代理 $FETCH_PROXY" >&2
  exit 1
fi

echo "共获取 $(wc -l <<<"$keys") 个 key，最多尝试 $MAX_TRY 个"

n=0
while read -r key; do
  ((n++)); ((n > MAX_TRY)) && break
  echo "[$n] 尝试 ${key:0:8}..."
  if docker exec "$CONTAINER" warpsocks license "$key"; then
    sleep 5   # 等隧道刷新
    if [[ "$(warp_state)" == "plus" ]]; then
      echo "成功：$key 已绑定，warp=plus"
      echo "$(date '+%F %T') $key" >> "$(dirname "$0")/warp-plus.log"
      exit 0
    fi
    echo "  命令成功但 trace 仍不是 plus，继续"
  else
    echo "  绑定失败（可能设备数已满或已失效）"
  fi
  sleep 2
done <<<"$keys"

echo "试了 $((n-1)) 个都没成功" >&2
exit 1

# cron 示例：每天 6 点检查一次
# 0 6 * * * /root/warpsocks/warp-plus-key.sh >> /root/warpsocks/cron.log 2>&1
```

