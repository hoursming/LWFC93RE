# LWFC93RE

LWFC93RE 的在线更新清单与发行附件仓库。

本仓库不包含玩家存档或个人配置。启动器内置“下载游戏”页，可以直接下载并安装完整客户端。

## 下载与升级

- AtomGit 首选发行页：<https://atomgit.com/hoursming/LWFC93RE/releases>
- GitHub 备用发行页：<https://github.com/hoursming/LWFC93RE/releases>
- 首次安装或从 v72.3 及更早版本升级，请下载完整包 `LWFC93RE_v72.4.zip`。
- 完整包不包含游戏客户端、玩家数据库、快照、`launcher.ini` 或本地日志。
- 从 v72.3 起，启动器的“在线更新”页会读取更新清单并安装后续版本。

## 在线更新

启动器按 `_internal/update_sources.json` 中配置的顺序读取 AtomGit 和 GitHub 清单。清单列出各增量组件的下载地址、大小和 SHA-256。AtomGit 清单或组件不可用时，启动器会切换到 GitHub 中名称和 SHA-256 相同的组件。

发布附件中的 `SHA256SUMS.txt` 提供完整包与更新组件的校验值。

## 文件说明

- `updates/latest-atomgit.json`：AtomGit 更新清单。
- `updates/latest-github.json`：GitHub 备用更新清单。
- `v72.4-launcher.zip`：启动器和说明。
- `v72.4-server-core.zip`：服务端程序。
- `v72.4-server-data.zip`：发生变化的版本清单和数据文件。
- `LWFC93RE_v72.4.zip`：用于首次安装和旧版升级的完整纯净包。

软件与游戏资源的权利归各自权利人所有。
