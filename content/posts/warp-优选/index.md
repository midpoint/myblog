+++
title = "Warp 优选"
date = 2026-12-02T07:26:40+08:00
draft = false
tags = []
categories = []
+++

# 1. 安装（需要 Go；或去 Releases 页下载对应架构的二进制）
go install github.com/peanut996/CloudflareWarpSpeedTest@latest
export PATH=$PATH:$(go env GOPATH)/bin

# 2. 扫 IPv4（全端口，每个 IP 测 10 次）
CloudflareWarpSpeedTest -n 200 -t 10 -all -o v4.csv

# 3. VPS 有 IPv6 的话再扫一遍 v6
CloudflareWarpSpeedTest -ipv6 -n 200 -t 10 -all -o v6.csv

# 4. 看结果（已按延迟排序），取前几个丢包率 0 的
head -6 v4.csv

# 5. 填进 .env 并验证，不通就换下一个
#    WARP_ENDPOINT=162.159.192.x:端口
cd ~/aicode/warpsocks
docker compose up -d
sleep 20
docker exec warpsocks warpsocks healthcheck

# 6. 对比效果
curl -o /dev/null -x socks5h://127.0.0.1:1080 -w '%{time_connect}s connect, %{speed_download} B/s\n' https://speed.cloudflare.com/__down?bytes=50000000