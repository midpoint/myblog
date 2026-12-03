+++
title = "tdesktop 同步上游操作清单"
date = 2026-12-03T14:07:31+08:00
draft = false
tags = []
categories = []
+++

# tdesktop 同步上游操作清单

仓库：midpoint/tdesktop（64Gram 系 fork），上游 upstream = https://github.com/TDesktop-x64/tdesktop
工作克隆：首尔服务器 ~/tdesktop。原则：**用 merge 不用 rebase；在 sync 分支上合并+构建验证，绿了才合回 dev。**
建议节奏：每 1~2 个月同步一次，攒太久冲突会成倍增加。

## 步骤

```bash
cd ~/tdesktop
git checkout dev
git pull origin dev

# 1. 拉上游，看落后多少
git fetch upstream
git log --oneline HEAD..upstream/dev | wc -l   # 待合入的提交数

# 2. 建当天的备份分支和同步分支（日期换成当天）
git branch backup-YYYYMMDD
git checkout -b sync-YYYYMMDD

# 3. 合并上游
git merge upstream/dev
```

## 冲突处理

高概率冲突就那几个频道注释功能碰过的文件，解法和 2026-12-02 那次一样：

| 文件 | 解法 |
|---|---|
| data/data_chat_filters.cpp | `#include` 取并集去重 |
| dialogs/dialogs_entry.cpp | 取上游列表，补回 `enhanced_settings.h`、`mainwidget.h` |
| dialogs/dialogs_row.cpp | 取上游列表，补回 `enhanced_settings.h` |
| history/view/history_view_top_bar_widget.cpp | 取上游列表，补回 `enhanced_settings.h` |
| window/window_peer_menu.cpp | include 取上游；函数三个全留：`addPeerNote`（自己的）+ `addPostStory` + `addStoryDrafts`（上游的） |

解完必查三项：

```bash
grep -rn "<<<<<<<" Telegram/SourceFiles/ | wc -l        # 必须为 0
grep -c "addPeerNote" Telegram/SourceFiles/window/window_peer_menu.cpp   # 声明+定义+调用，应 ≥3
grep -rn "PeerNotePrefix" Telegram/SourceFiles/dialogs/ | head          # 调用还在
```

⚠️ 上次最大的坑：`addPeerNote` 结尾的 `}` 在解冲突时被弄丢，引发 63 个 C2601 连锁报错。合并后逐个函数数一遍大括号配平，尤其是 window_peer_menu.cpp。

```bash
# 4. 对齐子模块（test262 两个 Skipping 是正常现象，构建用不上）
git submodule update --init --recursive

# 5. 提交并推送（commit 必须用 -m，网页终端里编辑器存不上会 Aborting）
git commit -m "Merge upstream/dev into sync-YYYYMMDD"
git push origin sync-YYYYMMDD
git push origin backup-YYYYMMDD
```

## 构建验证

1. Actions 页对 sync-YYYYMMDD 分支跑构建（没自动触发就 Run workflow 手动选分支）。
2. 常见报错速查：
   - **C2601 一大片** → 某个函数少了 `}`，看第一个报错回指的行号，那个函数就是没闭合的。
   - **C1060 out of heap space** → 并行编译爆内存；工作流里已有限制 `CL_MPCount=2`，还爆就改成 1 再推。
   - **CMake 配置期 non-target-directive 报错** → configure 已带 CMP0194=OLD 处理；若换了新子模块再现，看 win_manual_fixed_v3.yml 里那段注释。
3. 构建绿了才合回 dev：

```bash
git checkout dev
git merge sync-YYYYMMDD
git push origin dev
```

dev 没被动过的话，合并后的树和验证通过的完全一致，无需再构建一遍。
