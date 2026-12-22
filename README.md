# local-dev-env-map

[English](#english) | [中文](#中文)

## English

### Overview

`local-dev-env-map` is a runtime-neutral skill for agents. It maintains one shared plain-text record of local development tool and environment locations. It contains no runtime-specific code, scanning, detection, or refresh program. The installed `env.txt` starts with zero entries and can be appended to or updated by agents as they record or correct locations.

### Repository contents

- `SKILL.md`: skill metadata and operating rules read by the agent.
- `env.txt`: shared record file. In this repository it is empty and remains empty.

### Operating rules

These rules are advisory instructions for agents. The skill contains no validation or enforcement code.

1. Before looking up a local development tool or environment, read the installed `env.txt`.
2. If a corresponding entry exists, use the recorded location and do not repeat the lookup.
3. If no entry exists, perform only the lookup required by the current task.
4. After confirming a new location, append one entry to the end of `env.txt` as `name = absolute path`.
5. If an existing entry is confirmed to be outdated or incorrect, update the corresponding content in `env.txt` and leave unrelated entries intact.
6. Do not delete or reorder unrelated entries without cause. Do not scan the whole machine.

The file is an agent-maintained record, not a configuration source read by tools. Entries may be corrected by later agents; freshness is not verified automatically.

### Entry format

Use one UTF-8 line per entry. The first `=` separates the name from the path. Paths may contain spaces and must be written in full; do not use unresolved environment variables or placeholders.

```text
node = C:\Program Files\nodejs\node.exe
python = C:\Users\example\AppData\Local\Programs\Python\Python313\python.exe
JAVA_HOME = C:\Users\example\tools\jdk21\jdk-21
```

A name may identify a command, runtime, SDK, compiler, package manager, or environment variable. Record an executable for a command name and a directory for an environment or SDK name. Record only filesystem locations; do not include credentials, tokens, keys, connection strings, or other secrets.

To add an entry, append one UTF-8 line so existing entries remain unchanged. In PowerShell:

```powershell
Add-Content -LiteralPath '<skill directory>\env.txt' -Encoding UTF8 -Value 'node = C:\Program Files\nodejs\node.exe'
```

In a POSIX shell:

```sh
printf '%s\n' 'node = /usr/local/bin/node' >> "<skill directory>/env.txt"
```

These commands add one line. To update an existing entry, change only the corresponding line and leave other lines intact. No file lock, duplicate detector, or merge protocol is included. Concurrent writers are not coordinated, so keep each change to one complete line where possible.

### Installation

Place the `local-dev-env-map` directory in a skill directory scanned by your agent runtime. The parent directory and discovery mechanism depend on the runtime. The directory must contain `SKILL.md` and `env.txt`.

If the runtime does not scan skill directories, point the agent to the `SKILL.md` path directly.

PowerShell:

```powershell
$skillRoot = '<agent skill directory>'
$dest = Join-Path $skillRoot 'local-dev-env-map'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Path .\SKILL.md -Destination $dest
if (-not (Test-Path -LiteralPath (Join-Path $dest 'env.txt'))) {
    Copy-Item -Path .\env.txt -Destination $dest
}
```

POSIX shell:

```sh
skill_root='<agent skill directory>'
dest="$skill_root/local-dev-env-map"
mkdir -p "$dest"
cp SKILL.md "$dest/"
[ -e "$dest/env.txt" ] || cp env.txt "$dest/"
```

Replace `<agent skill directory>` with the value specified by your runtime. Both procedures preserve an existing installed `env.txt`. Install the skill outside the Git checkout so that entries added or updated by agents do not appear in the repository. After installation, confirm that the runtime can load `local-dev-env-map` (or point the agent to `SKILL.md`), then read `env.txt`.

### Portability

The skill depends only on `SKILL.md` and `env.txt`. It does not use runtime-specific APIs, scripts, or configuration. Agents that load directory-based skills can use it; skill discovery locations and loading behavior are defined by each runtime.

### Scope and limitations

- The record is local to one machine and one skill installation. It is not synchronized between installations, machines, users, or profiles.
- The skill does not install, remove, or modify development tools or environment variables. It only records locations discovered by agents.
- There is no automatic refresh, expiry, format validation, duplicate detection, or conflict resolution. The rules depend on agent compliance.
- Later agents may update an existing entry after confirming a change. Freshness is still not verified automatically; a recorded location can become stale after an upgrade, move, or uninstall until an agent updates it.
- The installed `env.txt` can contain local usernames and directory structure. Keep it out of version control and review it before sharing. The `env.txt` committed to this repository must remain empty.

### Contributing

Keep procedural rules in `SKILL.md` and descriptive documentation in `README.md`. Preserve the script-free, append-or-update design. Do not submit real local path records, credentials, or machine-specific information; use placeholder paths such as `C:\Users\example\...` in examples.

## 中文

### 概述

`local-dev-env-map` 是一个与运行时无关、供 agent 使用的 skill。它维护一份共享的纯文本记录，保存本机开发工具和环境的位置。它不包含运行时专用代码、扫描、检测或刷新程序。安装后的 `env.txt` 初始不含任何条目，由 agent 在记录位置或更正条目时追加或更新。

### 仓库内容

- `SKILL.md`：agent 读取的 skill 元数据和操作规则。
- `env.txt`：共享记录文件。在本仓库中，该文件为空，并且保持为空。

### 运行规则

这些规则是给 agent 的建议性说明。本 skill 不包含验证或强制执行代码。

1. 在查找本机开发工具或环境前，读取已安装的 `env.txt`。
2. 若已有对应条目，采用其中记录的位置，不重复查找。
3. 若没有对应条目，仅执行当前任务所需的最小范围查找。
4. 确认新位置后，向 `env.txt` 末尾追加一行：`名称 = 绝对路径`。
5. 确认已有条目已过期或错误时，更新 `env.txt` 中对应内容，并保留其他无关条目。
6. 不无故删除或重排无关条目。不扫描整台机器。

该文件是由 agent 维护的记录，不是工具读取的配置来源。条目可由后续 agent 更正；其时效性不会自动验证。

### 条目格式

每行一个 UTF-8 条目。第一个 `=` 将名称与路径分开。路径可以包含空格，必须完整写出；不要使用未展开的环境变量或占位符。

```text
node = C:\Program Files\nodejs\node.exe
python = C:\Users\example\AppData\Local\Programs\Python\Python313\python.exe
JAVA_HOME = C:\Users\example\tools\jdk21\jdk-21
```

名称可以标识命令、运行时、SDK、编译器、包管理器或环境变量。命令名记录可执行文件，环境或 SDK 名称记录目录。只记录文件系统位置；不要包含凭据、令牌、密钥、连接字符串或其他机密。

新增条目时使用追加写入，以保留已有条目。在 PowerShell 中：

```powershell
Add-Content -LiteralPath '<skill directory>\env.txt' -Encoding UTF8 -Value 'node = C:\Program Files\nodejs\node.exe'
```

在 POSIX shell 中：

```sh
printf '%s\n' 'node = /usr/local/bin/node' >> "<skill directory>/env.txt"
```

上述命令会新增一行。更新已有条目时，只修改对应行，并保留其他无关行。本 skill 不包含文件锁、重复检测器或合并协议。并发写入不受协调，因此每次修改应尽量只涉及一个完整行。

### 安装

将 `local-dev-env-map` 目录放入 agent 运行时所扫描的 skill 目录。父目录和发现机制由运行时决定。该目录必须包含 `SKILL.md` 和 `env.txt`。

如果运行时不会扫描 skill 目录，请直接将 `SKILL.md` 的路径提供给 agent。

PowerShell：

```powershell
$skillRoot = '<agent skill directory>'
$dest = Join-Path $skillRoot 'local-dev-env-map'
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Path .\SKILL.md -Destination $dest
if (-not (Test-Path -LiteralPath (Join-Path $dest 'env.txt'))) {
    Copy-Item -Path .\env.txt -Destination $dest
}
```

POSIX shell：

```sh
skill_root='<agent skill directory>'
dest="$skill_root/local-dev-env-map"
mkdir -p "$dest"
cp SKILL.md "$dest/"
[ -e "$dest/env.txt" ] || cp env.txt "$dest/"
```

将 `<agent skill directory>` 替换为运行时指定的值。两种方式都会保留已安装的 `env.txt`。请将 skill 安装在 Git 检出目录之外，使 agent 追加或更新的条目不会出现在仓库中。安装后，确认运行时能够加载 `local-dev-env-map`（或直接将 `SKILL.md` 的路径提供给 agent），然后读取 `env.txt`。

### 可移植性

本 skill 仅依赖 `SKILL.md` 和 `env.txt`。它不使用运行时专用的 API、脚本或配置。能够加载目录式 skill 的 agent 均可使用本 skill；skill 的发现位置和加载行为由各运行时定义。

### 适用范围与限制

- 该记录仅限一台机器和一个 skill 安装实例，不会在安装实例、机器、用户或 profile 之间同步。
- 本 skill 不安装、移除或修改开发工具或环境变量；它只记录 agent 已发现的位置。
- 没有自动刷新、过期处理、格式验证、重复检测或冲突解决机制。规则依赖 agent 遵守。
- 后续 agent 可在确认变化后更新已有条目。时效性仍不会自动验证；升级、移动或卸载后，已记录的位置在 agent 更新前可能失效。
- 安装后的 `env.txt` 可能包含本机用户名和目录结构。请不要将其纳入版本控制，并在分享前检查内容。提交到本仓库的 `env.txt` 必须保持为空。

### 贡献

将程序性规则放在 `SKILL.md`，说明性文档放在 `README.md`。保留无脚本、可追加或更新的设计。不要提交本机真实路径记录、凭据或机器特定信息；示例使用 `C:\Users\example\...` 等占位路径。
