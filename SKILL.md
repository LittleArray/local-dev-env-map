---
name: local-dev-env-map
description: 本机开发工具与开发环境位置共享记录；在查找命令路径、搜索磁盘或猜测路径前先读它。
---

# 本地开发工具与环境位置

本 skill 提供一份由所有 agent 共同维护的本机开发工具、运行时、SDK 和环境变量位置记录：`env.txt`。

1. 需要定位开发工具或环境时，先读 `env.txt`；已有对应条目时优先采用，不重复探测。
2. 没有对应条目时才做针对当前任务的最小探测；确认后，把新发现追加到文件末尾：`名称 = 绝对路径`。
3. 确认已有条目已过期或错误时，可以更新 `env.txt` 中的对应内容，并保留其他无关条目；不无故删除或重排，不主动扫描整机。

工具名（如 `node`）、环境名（如 `JDK`）和环境变量名（如 `JAVA_HOME`）都可以作名称。使用 UTF-8 写入，不用整文件覆盖无关内容；追加命令示例：

```powershell
Add-Content -LiteralPath '<本 skill 目录>\env.txt' -Encoding UTF8 -Value 'node = C:\Program Files\nodejs\node.exe'
```
