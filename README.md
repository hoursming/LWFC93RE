# LWFC93RE

LWFC93RE 的在线更新清单与发行附件仓库。

本仓库不包含玩家存档或个人配置。启动器提供本地模式与官方模式，两者可以共用同一个客户端目录。

## 下载与升级

- AtomGit 首选发行页：<https://atomgit.com/hoursming/LWFC93RE/releases>
- GitHub 备用发行页：<https://github.com/hoursming/LWFC93RE/releases>
- 首次安装或从旧版本升级，请下载完整包 `LWFC93RE_v72.9.zip`。
- 完整包不包含客户端、玩家数据库、快照、启动路径配置或本地日志。
- 从 v72.3 起，启动器的“在线更新”页会读取更新清单并安装后续版本。

## 双模式

- 本地模式使用本地服务端和本地补丁。
- 官方模式只打开用户单独选择的官方启动器，由官方启动器负责客户端的资源热更与大版本更新。
- 两者可以是同一个客户端目录：本地补丁不在官方文件清单里，官方更新不会改动它们，也不需要切换前删除或还原补丁。
- 内置下载页仍可安装独立的本地客户端，作为可选项。

## 在线更新

启动器按 `_internal/update_sources.json` 中配置的顺序读取 AtomGit 和 GitHub 清单。AtomGit 清单或组件不可用时，启动器会切换到 GitHub 中名称和 SHA-256 相同的组件。

从 v72.3 升级后，新启动器会把旧仓库地址迁移到当前地址，并将 AtomGit 放在首选位置。玩家额外添加的更新源会保留原顺序。

发布附件中的 `SHA256SUMS.txt` 提供完整包与更新组件的校验值。

## 文件说明

- `updates/latest-atomgit.json`：AtomGit 更新清单。
- `updates/latest-github.json`：GitHub 备用更新清单。
- `v72.9-launcher.zip`：启动器和说明。
- `v72.9-server-core.zip`：服务端程序。
- `v72.9-server-data.zip`：发生变化的版本清单。
- `LWFC93RE_v72.9.zip`：用于首次安装和旧版升级的完整纯净包。

软件与游戏资源的权利归各自权利人所有。
